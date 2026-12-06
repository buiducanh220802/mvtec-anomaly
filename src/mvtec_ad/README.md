# Mã nguồn `mvtec_ad`

Đây là vị trí cho package Python dùng chung của dự án. Mốc hiện tại chỉ tạo cấu trúc thư mục; các module bên dưới là sơ đồ triển khai, chưa có logic thực thi.

| Module/thư mục dự kiến | Trách nhiệm |
| --- | --- |
| `cli.py` | Điểm vào các tác vụ kiểm tra dữ liệu, fit, đánh giá, suy luận và tạo báo cáo |
| `config.py` | Đọc và kiểm tra cấu hình |
| `data.py` | Đọc ảnh/mask và áp dụng biến đổi đồng bộ |
| `manifests.py` | Danh sách mẫu, splits và checksum dữ liệu |
| `backends/anomalib_backend.py` | Adapter cho implementation Anomalib |
| `backends/native_backend.py` | Adapter cho implementation PyTorch tự viết |
| `native/features.py` | Trích xuất và ghép patch features từ CNN pretrained |
| `native/coreset.py` | Greedy k-center chọn memory bank đại diện |
| `native/patchcore.py` | Nearest neighbor, image scoring và anomaly map |
| `evaluation.py` | Chỉ số theo category và tổng hợp coverage/macro mean |
| `artifacts.py` | Lưu config, scores, maps, metadata và checkpoint |
| `visualization.py` | Ảnh minh họa và heatmap |
| `reporting.py` | Tạo bảng và báo cáo từ kết quả thực tế |

Notebook gọi lại các module này. Hai backend dùng cùng giao thức dữ liệu và đầu ra để so sánh được. Logic native giữ độc lập với model/sampler/scoring của Anomalib.
