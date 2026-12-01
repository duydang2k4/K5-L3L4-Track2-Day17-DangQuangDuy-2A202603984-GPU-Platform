# S1 — Optimization notes

## Baseline và profile

- Tag baseline: `baseline`
- Nút thắt mình nhận định:
  - Thời gian chờ dữ liệu: 9.1 ms/step.
  - Move + compute: 28.2 ms/step.
  - Self CUDA time: convolution backward 52.16%, convolution forward 22.11%, optimizer SGD 10.96% (dòng self CUDA của optimizer).
- Diễn giải của mình: Convolution forward và backward chiếm tổng cộng 74.27% Self CUDA time, trong đó backward là nút thắt tính toán lớn nhất. Thời gian chờ dữ liệu chiếm khoảng 24.4% tổng hai thành phần median, cho thấy pipeline dữ liệu cũng có dư địa tối ưu. Tuy nhiên, move + compute bao gồm cả truyền dữ liệu và tính toán, không đồng nghĩa với thời gian GPU thuần. Mình ưu tiên thử tăng batch size để cải thiện throughput, sau đó thử tăng số worker để giảm thời gian chờ dữ liệu. Profile sử dụng baseline FP32 và không phản ánh trực tiếp hiệu quả của các cấu hình tối ưu. Không cộng các dòng CUDA total lồng nhau vì có thể đếm trùng.
- Trace Perfetto: Log mới đã báo đường dẫn `results/s1/trace_baseline.json`. Chưa xác minh trực tiếp file tồn tại hoặc mở được trong [Perfetto](https://ui.perfetto.dev); cần kiểm tra trên máy chạy benchmark.

## Các lượt đo

| Tag | Thay đổi duy nhất so với lượt trước | Train img/s | Epoch (s) | Infer img/s | p50 (ms) | p95 (ms) | Cold (s) | Agreement | Valid |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| `baseline` | Mốc ban đầu: batch train/infer 16, workers 0 | 668 | 15.0 | 1360 | 6.20 | 7.73 | 0.19 | 1.000 | true |
| `batch32` | `BATCH_SIZE`: 16 → 32 | 934 | 10.7 | 1601 | 5.54 | 6.75 | 0.15 | 1.000 | true |
| `infer32` | `INFER_BATCH`: 16 → 32 | 912 | 11.0 | 1966 | 7.33 | 7.63 | 0.16 | 1.000 | true |
| `workers2` | `NUM_WORKERS`: 0 → 2 | 616 | 16.2 | 257 | 7.32 | 37.77 | 6.71 | 1.000 | true |

## Phân tích từng lượt

### `batch32`

- Giả thuyết trước khi sửa: Tăng batch size giúp GPU xử lý nhiều ảnh trong mỗi step, phân bổ chi phí kernel launch và optimizer trên nhiều ảnh hơn, từ đó tăng training throughput.
- Kết quả train so với baseline: throughput tăng từ 668 lên 934 img/s (+39.8%); thời gian mỗi epoch giảm từ 15.0 xuống 10.7 s (-28.7%).
- Lưu ý: `INFER_BATCH` không đổi; không kết luận thay đổi `BATCH_SIZE` là nguyên nhân trực tiếp làm inference tăng.
- Diễn giải của mình: Kết quả phù hợp với giả thuyết tăng hiệu quả xử lý theo batch. Tuy nhiên, chưa có profile sau tối ưu để xác nhận mức sử dụng GPU hoặc chi phí kernel thực sự thay đổi. Batch lớn hơn cũng có thể tăng bộ nhớ GPU và thay đổi số lần cập nhật trọng số mỗi epoch.

### `infer32`

- Giả thuyết trước khi sửa: Tăng inference batch size giúp xử lý nhiều ảnh trong một lượt forward, tăng throughput nhưng có thể làm tăng latency của mỗi lượt inference.
- So với `batch32`: inference throughput 1601 → 1966 img/s (+22.8%); p95 6.75 → 7.63 ms (+13.0%); p50 5.54 → 7.33 ms (+32.3%).
- Diễn giải đánh đổi throughput/latency của mình: Batch inference 32 phù hợp hơn khi ưu tiên số ảnh xử lý mỗi giây. Đổi lại, latency đo được tăng so với `batch32`, dù p95 vẫn thấp hơn baseline khoảng 1.3%. Training throughput giảm khoảng 2.4% dù cấu hình train không đổi; chưa đủ bằng chứng để quy sự giảm này cho `INFER_BATCH`.

### `workers2`

- Giả thuyết trước khi sửa: Sử dụng hai DataLoader worker có thể chuẩn bị dữ liệu song song với quá trình tính toán trên GPU, giảm thời gian chờ dữ liệu và tăng throughput.
- So với `infer32`: train 912 → 616 img/s (-32.5%); inference 1966 → 257 img/s (-86.9%); p95 7.63 → 37.77 ms (4.95 lần); cold 0.16 → 6.71 s (41.94 lần).
- Diễn giải vì sao lượt này không giúp ích: Chi phí khởi tạo tiến trình worker, giao tiếp liên tiến trình và truyền dữ liệu có thể lớn hơn lợi ích của việc tải dữ liệu song song. Trên Windows, cơ chế spawn có thể làm tăng đáng kể chi phí khởi tạo worker. Cold time và p95 tăng mạnh phù hợp với giả thuyết này, nhưng chưa có profile riêng của `workers2` để xác nhận nguyên nhân. Với workload hiện tại, giữ `NUM_WORKERS = 0` cho kết quả tốt hơn.

## Lựa chọn cuối

- Tag được chọn: `infer32` (ưu tiên throughput tổng thể).
- Cấu hình code tương ứng:

  ```python
  BATCH_SIZE = 32
  INFER_BATCH = 32
  NUM_WORKERS = 0
  ```

- Lý do chọn và giới hạn: So với baseline, training throughput tăng 36.5%, inference throughput tăng 44.6%, epoch time giảm 26.7%, p95 giảm 1.3% và cold time giảm 15.8%. p50 tăng 18.2%. Cấu hình đạt Agreement = 1.000 và Valid = true theo benchmark được cung cấp. Nếu ưu tiên training throughput hoặc latency inference thay vì inference throughput, `batch32` là lựa chọn phù hợp hơn. Kết luận dựa trên các lượt đo được cung cấp, giả định các thay đổi cấu hình được áp dụng tích lũy. Chưa có số liệu về độ biến thiên qua nhiều lần chạy, bộ nhớ GPU, profile sau tối ưu hoặc chất lượng hội tụ khi huấn luyện; Agreement không thay thế đánh giá chất lượng mô hình. Cần lặp lại benchmark trong cùng điều kiện để xác nhận tính ổn định.

## Benchmark evidence

- [baseline](../../results/s1/bench_baseline.json)
- [batch32](../../results/s1/bench_batch32.json)
- [infer32](../../results/s1/bench_infer32.json)
- [workers2](../../results/s1/bench_workers2.json)

Các liên kết trên được giữ nguyên theo cấu trúc dự án đã cung cấp; chưa kiểm tra trực tiếp nội dung các file JSON.
