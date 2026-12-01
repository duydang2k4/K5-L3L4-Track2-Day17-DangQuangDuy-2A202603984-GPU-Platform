# Báo cáo cá nhân · Lab 17


## 1. Thông tin học viên

- Họ và tên: Đặng Quang Duy
- MSSV: 2A202603984
- Lớp: Track 2 L34
- Email: dqduy4444@gmail.com
- Link repo bài nộp: https://github.com/duydang2k4/K5-L3L4-Track2-Day17-DangQuangDuy-2A202603984-GPU-Platform.git
- Ngày học Day17 theo lịch lớp: 01/12/2026
- S1 và S2: Windows 10, GTX 1650; chi tiết trong [env](../../results/env.json) và [local](../../results/local.json).
- Nguồn S1: benchmark GPU local, không phải fixture.

## 2. Cách làm và kết quả

S1 đo baseline, profile và các cấu hình tối ưu. Tôi cần đối chiếu [STACK](../../submission/s1/STACK.md), [OPTIMISE](../../submission/s1/OPTIMISE.md), từng benchmark trong [results/s1](../../results/s1/) và [export S1](../../results/s1.json) với code, commit và máy chạy. Tag được chọn là `infer32`; hạn chế về độ biến thiên và profile đã nêu trong OPTIMISE.

S2: dự đoán do Codex đề xuất trước đo, lưu ở [predictions](../../submission/s2/predictions.yaml), commit `710e8b2`. [FINDINGS](../../submission/s2/FINDINGS.md) dẫn matrix, scaling, shard và mô phỏng; [export S2](../../results/s2.json) gom các kết quả. Matrix đủ 12 ô; shard đúng 6000 kiện, imbalance 1.03. Hai policy chỉ được so sánh trên seed và điều kiện trong bằng chứng.

S3: thiết kế phân loại kiện hàng trong [DESIGN](../../submission/s3/DESIGN.md), [design.yaml](../../submission/s3/design.yaml), [Deployment](../../submission/s3/manifests/classifier.yaml) và [Service](../../submission/s3/manifests/service.yaml). Đây là phương án giả định, chưa triển khai; image và readiness cần được hiện thực hóa. Số tải, chi phí và hiệu năng ingest là giả định, không phải phép đo.

## 3. Quyết định và giới hạn

Queue policy có p95 1 s so với 157 s của CPU policy trên seed 1005; xem số worker-giây và chi phí trong FINDINGS. Kết quả là mô phỏng IO-bound, không chứng minh hiệu năng trên mọi seed hay ứng dụng. Hệ số Amdahl hiệu dụng khoảng 0.374 bao gồm overhead, không chỉ mã tuần tự.

GPU benchmark `infer32` đạt khoảng 1966.19 ảnh/s theo S1, nhưng dùng batch 32 nên không tự chứng minh throughput của dịch vụ online. Trước vấn đáp, tôi cần kiểm tra nguồn, đơn vị và điều kiện của từng số.

## 4. Tự đánh giá và khó khăn

`status` báo 14/14 mục hiện diện, `s3 check` đạt 19/19 và `grade` ước tính 65/67 điểm script công khai; đây không phải điểm chính thức, ngưỡng GPU chưa hiệu chuẩn và TA chưa chấm. Các manifest là minh họa với image placeholder; ứng dụng chưa được triển khai. Terminal Windows gặp lỗi mã hóa ký tự khi chạy shard; đặt `PYTHONUTF8=1` rồi chạy lại.

Các benchmark S1 được commit cùng nhau sau khi đo tại commit `3a78512`; lịch sử không có commit riêng cho từng lượt tối ưu. Tôi giữ nguyên trình tự lịch sử và các bằng chứng đo hiện có.


## 5. Tham khảo

Hướng dẫn, code và benchmark trong repo. Codex hỗ trợ dự đoán CP3, viết code S2 và soạn nháp phân tích, thiết kế và báo cáo; tôi đã rà soát, và TA đồng ý với cách làm này theo trao đổi của tôi. Các giả định chi phí và tải không phải báo giá hoặc số đo bên ngoài.
