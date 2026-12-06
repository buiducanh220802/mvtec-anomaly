# Notebooks

Notebook dùng để giải thích, khám phá dữ liệu, chạy mã trong `src/` và hiển thị kết quả. Kaggle là môi trường chạy được đề xuất cho baseline đầu tiên; có thể bổ sung notebook Colab khi cần.

| Notebook dự kiến | Nội dung |
| --- | --- |
| `01_understand_data.ipynb` | Kiểm tra cấu trúc MVTec AD, số mẫu, ảnh tốt/ảnh lỗi và masks |
| `02_run_on_kaggle.ipynb` | Kiểm tra môi trường, nạp mã nguồn/cấu hình, chạy backend và xuất artifacts |

Hiện thư mục mới có hướng dẫn; notebook thực thi sẽ được viết khi pipeline tối thiểu đã sẵn sàng.

Notebook Kaggle cần chạy từ đầu đến cuối trên một session sạch, ghi phiên bản thư viện và thiết bị, kiểm tra đường dẫn dataset được gắn vào session, rồi lưu kết quả theo run. Bắt đầu với `bottle`; cấu hình smoke và reference phải được phân biệt rõ. Khi chuyển sang native, tái sử dụng cùng giao thức đánh giá.

Không lưu output cell lớn hoặc chèn toàn bộ anomaly maps/checkpoint vào tệp notebook. Lưu artifacts riêng, chọn một số hình nhỏ để minh họa.
