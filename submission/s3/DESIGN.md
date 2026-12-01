# Phân loại ảnh kiện hàng tại trạm


## 1. Ứng dụng và tải

Nhân viên tại trạm gửi ảnh kiện để phân loại và định tuyến. Giả định tải tăng 100 lần từ 30 lên 3000 ảnh/s peak, peak gấp 3 trung bình và SLO p95 200 ms. Các giả định cần kiểm tra bằng lưu lượng thực tế. Mỗi ảnh qua kiểm tra đầu vào, hàng đợi, phân loại GPU và trả kết quả.

## 2. Nút thắt và bằng chứng

Inference batch 32 của S1 đạt 1966.19 ảnh/s và p95 7.63 ms trên GTX 1650. Đây là benchmark batch, không chứng minh throughput hay p95 dịch vụ trực tuyến. S2 W1 processes đạt 1.99× ở 8 process, nên tiền xử lý Python có thể gặp giới hạn scaling; cần đo lại workload thật. Trong mô phỏng IO-bound, p95 queue là 1 s so với CPU 157 s; số đó không phải latency ứng dụng.

## 3. Sizing

Tại 3000 request/s, ρ = 0.7, ingest giả định 500 request/s/replica cần ceil(3000/(500×0.7)) = 9 replica. GPU dùng throughput S1 làm ước lượng sơ bộ cần ceil(3000/(1966.19×0.7)) = 3 replica. Theo Little, L = λW: ingest với thời gian trung bình giả định W = 0.05 s có 150 request in flight; classifier với thời gian trung bình giả định W = 0.006 s có 18 request in flight. Thời gian trung bình này chưa được đo trên dịch vụ và không suy ra từ p95 benchmark; cần đo lại trong điều kiện tải thực. Headroom tại cold start GPU: 3000×0.157988 ≈ 474 request; thời gian này không bao gồm tải image, lập lịch và khởi tạo hạ tầng, vì vậy phải đo cold start pod thực tế.

## 4–6. Kiến trúc, GPU và manifest

```mermaid
flowchart LR
  A[Trạm nhận ảnh] --> B[Ingest: Deployment CPU]
  B --> Q[Hàng đợi có backpressure]
  Q --> C[Classifier: Deployment GPU]
  C --> D[Kết quả / xử lý thủ công]
```

Scale ingest theo queue; scale classifier theo queue age/depth và giới hạn tối đa. CPU không phải tín hiệu đủ tốt cho worker chờ IO như S2 cho thấy. Mỗi classifier giữ một GTX 1650 riêng, 1 GPU/replica; một team dùng riêng, dự kiến quota tối đa 3 GPU qua Kueue. Không chọn time-slicing vì chưa đo được ảnh hưởng p95; GPU thực tế và quota cần kiểm chứng trên cluster. Hai manifest là thiết kế minh họa, chưa thể triển khai: image là placeholder và endpoint `/ready` chưa được cài hoặc kiểm chứng. Trước khi chạy thật cần build/publish image chứa model và server, bảo đảm `/ready` chỉ trả HTTP thành công sau khi tải và kiểm tra model thành công (trả lỗi khi chưa sẵn sàng), rồi kiểm thử probe và tích hợp scaler/Kueue. Không có bằng chứng rằng các bước đó đã được thực hiện.

## 7. Khi hỏng

Ảnh lỗi: theo dõi tỷ lệ giải mã thất bại theo trạm, chuyển kiểm tra thủ công. Model không tải được: readiness không đạt, loại pod khỏi service và rollback. Burst làm queue age tăng: theo dõi queue age và p95, scale và backpressure; khi đạt quota, chuyển yêu cầu vượt tải để xử lý sau.

## 8. Chi phí

Giả định giá $1/GPU-giờ, không phải báo giá. Nếu giữ 1 GPU cả ngày: 24 GPU-giờ/ngày; giữ 3 cả ngày: 72. Kịch bản 1 GPU trong 22 giờ và 3 GPU trong 2 giờ là 28 GPU-giờ, $28/ngày. Với trung bình 1000 request/s tương ứng 86.4 triệu request/ngày, chi phí GPU là khoảng $0.000324/1000 request; chưa tính CPU, lưu trữ, mạng, dự phòng hoặc vận hành. Phương án rẻ hơn là batch lớn hơn hoặc chia sẻ GPU; cần benchmark lại latency và rủi ro tranh chấp trước khi chọn.
