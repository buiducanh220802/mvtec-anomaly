# Industrial Visual Anomaly Detection on MVTec AD

Dự án phát hiện và khoanh vùng bất thường trên ảnh sản phẩm công nghiệp, sử dụng MVTec AD gốc. Mục tiêu là xây dựng baseline có thể tái lập, hiểu thuật toán và trình bày kết quả thực nghiệm trong portfolio/CV.

Hai hướng triển khai theo thứ tự:

1. **Anomalib PatchCore:** baseline tham chiếu, pipeline đánh giá và báo cáo đầu tiên.
2. **Native PatchCore bằng PyTorch:** tự viết các thành phần thuật toán và so sánh trên cùng giao thức.

## Trạng thái hiện tại

Đã có hướng dẫn cho agent, thiết kế được chấp thuận và khung thư mục. Mã mô hình, cấu hình chạy, notebook thực thi, môi trường dependency và kết quả benchmark sẽ được bổ sung ở các bước tiếp theo.

## Cấu trúc thư mục

```text
mvtec-anomaly-detection/
├── AGENTS.md                      # Điểm vào hướng dẫn cho agent
├── Agent.md                       # Quy tắc làm việc của dự án
├── README.md
├── .gitignore
├── configs/                       # Cấu hình backend và mức chạy
├── src/
│   └── mvtec_ad/                   # Mã Python dùng chung
│       ├── backends/              # Adapter Anomalib và native
│       └── native/                # Các thành phần PatchCore tự viết
├── notebooks/                     # Khám phá dữ liệu và chạy trên Kaggle
├── tests/
│   ├── unit/                      # Kiểm tra từng thành phần
│   ├── integration/               # Kiểm tra pipeline kết hợp
│   └── fixtures/                  # Dữ liệu nhỏ cho kiểm tra
├── docs/
│   └── superpowers/
│       ├── specs/                 # Thiết kế dự án
│       └── plans/                 # Kế hoạch cho các mốc tiếp theo
├── reports/
│   └── figures/                   # Hình được chọn cho báo cáo
├── data/                          # Dữ liệu nguồn, gitignored
├── results/                       # Artifacts theo run, gitignored
└── checkpoints/                   # Model/memory bank, gitignored
```

Các thư mục trống dùng `.gitkeep` để có thể lưu cấu trúc trong Git. Gốc dự án là `D:\ProjectCV\mvtec-anomaly-detection`; `D:\ProjectCV` là workspace cha chứa nhiều dự án. Thực hiện các thao tác của dự án từ thư mục `mvtec-anomaly-detection/`.

## Trách nhiệm các phần

| Phần | Vai trò |
| --- | --- |
| [configs](configs/README.md) | Giữ tham số thực nghiệm tách khỏi mã |
| [src/mvtec_ad](src/mvtec_ad/README.md) | Dữ liệu, backends, đánh giá, lưu kết quả và báo cáo |
| [notebooks](notebooks/README.md) | Giải thích, gọi mã trong `src/` và xem kết quả |
| [tests](tests/README.md) | Kiểm chứng thuật toán và giao thức |
| [docs](docs/README.md) | Hướng dẫn học và tài liệu thiết kế |
| [reports](reports/README.md) | Báo cáo từ các run đã thực sự chạy |

## Lộ trình

1. Thiết lập môi trường và kiểm tra dữ liệu MVTec AD.
2. Xây pipeline tối thiểu và notebook Kaggle chạy Anomalib trên `bottle`.
3. Xuất checkpoint, raw scores, anomaly maps và báo cáo đầu tiên.
4. Mở rộng đánh giá tới đủ 15 category.
5. Tự cài đặt PatchCore, so sánh hai implementation và hoàn thiện nội dung CV.

Chỉ số chính là image AUROC và pixel AUROC. Mỗi category fit từ `train/good`; official test được giữ cho đánh giá. Mỗi run cần lưu cấu hình, seed, phiên bản thư viện và thông tin dữ liệu để tái lập.

## Tài liệu và nguồn

- [Hướng dẫn làm việc](Agent.md).
- [Thiết kế dự án](docs/superpowers/specs/2026-12-06-mvtec-ad-baselines-design.md).
- [MVTec AD chính thức](https://www.mvtec.com/research-teaching/datasets/mvtec-ad).
- [PatchCore paper](https://arxiv.org/abs/2106.08265).
- [Anomalib](https://github.com/open-edge-platform/anomalib).
