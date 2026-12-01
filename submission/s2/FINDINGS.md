# S2 — Findings

Dự đoán được ghi ở commit `710e8b2`, trước matrix. Dự đoán được AI đề xuất theo yêu cầu và cần người nộp tự kiểm chứng, giải thích.

| Workload / mode | Dự đoán | Đo (speed-up) |
|---|---:|---:|
| W1 threads | 0.90 | 1.03 |
| W1 processes | 3.00 | 1.91 |
| W1 async | 0.90 | 1.00 |
| W2 threads | 3.00 | 3.77 |
| W2 processes | 1.50 | 1.58 |
| W2 async | 1.00 | 0.97 |
| W3 threads | 6.00 | 7.94 |
| W3 processes | 3.00 | 4.70 |
| W3 async | 6.00 | 7.93 |

W1 processes thấp hơn dự đoán: spawn và điều phối là những chi phí có thể làm giảm tốc độ; kết quả này không đo riêng từng chi phí. Threads và async gần 1 do W1 là tính toán Python, không có lợi ích đáng kể từ chồng lấp IO. Threads W2 nhanh hơn dự đoán, phù hợp với hashing trong C có thể nhả GIL. W3 vượt dự đoán vì có thể chồng lấp thời gian chờ server; kết quả cụ thể phụ thuộc máy và tải. Các số từ [matrix](../../results/s2/matrix.json) là một lượt đo, không có khoảng tin cậy.

Đường [W1 scaling](../../results/s2/scale_w1_processes.json) có S(1,2,4,8) = 1.00, 1.62, 1.93, 1.99. Fit bình phương tối thiểu với `1/S = s + (1-s)/n` cho s ≈ 0.374; đây là phần không scale hiệu dụng, gồm overhead và nhiễu, không chứng minh 37.4% mã là tuần tự thuần.

[Shard](../../results/s2/shard.json) xử lý đúng 6000 kiện, không mất/trùng, imbalance khoảng 1.03. Hai policy trên cùng seed 1005 và cold start 0.158 s: CPU p95 157 s, 241 worker-giây, chi phí 29268.8; queue p95 1 s, 510 worker-giây, chi phí 510.0. Queue dùng thêm worker nhưng giảm mạnh thời gian chờ trên trace này; không suy ra kết quả giống vậy ở seed ẩn hoặc cold start dài hơn. [CPU](../../results/s2/autoscale_cpu_sim.json) · [queue](../../results/s2/autoscale_queue_sim.json).
