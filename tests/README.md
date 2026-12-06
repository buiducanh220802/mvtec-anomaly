# Kiểm chứng

| Thư mục | Trách nhiệm |
| --- | --- |
| `unit/` | Kiểm tra từng phép tính hoặc quy tắc dữ liệu độc lập |
| `integration/` | Kiểm tra sự kết hợp giữa data, backend, evaluator và artifacts |
| `fixtures/` | Dữ liệu giả lập nhỏ, có nguồn gốc rõ, phục vụ kiểm tra |

Kiểm tra được bổ sung cùng phần triển khai tương ứng. Ưu tiên các bất biến trong [Agent.md](../Agent.md): ảnh/mask khớp hình học, test không vào fit, nearest neighbor đúng, coreset không trùng, scoring đúng, AUROC/coverage đúng và checkpoint nạp lại cho kết quả tương đương.

Không đưa dataset MVTec AD vào fixtures. Đường chạy fixture và đánh giá trên MVTec thật phải được ghi nhận riêng. Ở mốc dựng thư mục chưa có test thuật toán để chạy.
