# Cấu hình thực nghiệm

Thư mục này sẽ chứa các cấu hình YAML cho hai backend và hai mức chạy:

| Tệp dự kiến | Mục đích |
| --- | --- |
| `anomalib_smoke.yaml` | Kiểm tra đường chạy Anomalib trên tập con nhỏ |
| `anomalib_reference.yaml` | Đánh giá Anomalib theo giao thức reference |
| `native_smoke.yaml` | Kiểm tra đường chạy bản PyTorch tự viết |
| `native_reference.yaml` | Đánh giá bản native với cấu hình tương ứng |

Các tệp YAML được tạo khi schema config và entrypoint được triển khai. Chưa có lệnh chạy cấu hình ở mốc dựng thư mục này.

Cấu hình cần quản lý data root, category, backend, seed, device, preprocessing, backbone, feature layers, coreset ratio và output directory. Tham số thực nghiệm dùng chung của hai backend phải khớp theo [thiết kế](../docs/superpowers/specs/2026-12-06-mvtec-ad-baselines-design.md).
