# Hướng dẫn làm việc với dự án MVTec AD

Tệp này dành cho AI agent và người đóng góp trong repo. Đọc cùng [thiết kế dự án](docs/superpowers/specs/2026-12-06-mvtec-ad-baselines-design.md) trước khi thay đổi mã hoặc giao thức thực nghiệm. Yêu cầu mới nhất của người dùng quyết định phạm vi công việc hiện tại; không tự mở rộng sang các mốc chưa được yêu cầu.

## 1. Mục tiêu dự án

Xây dựng một dự án Computer Vision có thể tái lập cho bài toán **phát hiện và khoanh vùng bất thường trên ảnh công nghiệp**, sử dụng **MVTec AD gốc**.

Dự án có hai implementation trong cùng repo, thực hiện theo thứ tự:

1. **Anomalib:** tạo baseline PatchCore tham chiếu, pipeline đánh giá và báo cáo đầu tiên.
2. **PyTorch native:** tự cài đặt các thành phần PatchCore, kiểm chứng rồi so sánh với baseline.

Đầu ra cần có: mã chạy được, cấu hình và môi trường tái lập, checkpoint, raw scores, anomaly maps, bảng kết quả, phân tích lỗi, hướng dẫn học và mô tả dự án để đưa vào CV ứng tuyển.

PatchCore dùng CNN pretrained để trích xuất đặc trưng cố định và fit memory bank từ ảnh tốt. Không mô tả quá trình này là huấn luyện CNN từ đầu. Không nhầm MVTec AD với MVTec AD 2, LOCO AD hoặc 3D-AD.

## 2. Cách phối hợp và hướng dẫn người học

- Trao đổi và giải thích bằng tiếng Việt; tên module, hàm, biến và cấu hình dùng tiếng Anh.
- Giải thích mục đích của mỗi bước, lệnh cần chạy, đầu ra cần thấy và cách nhận biết lỗi.
- Làm theo từng mốc có thể kiểm tra được; giúp người dùng hiểu để tự chạy lại và trình bày khi phỏng vấn.
- Trước khi hỏi, đọc tài liệu và mã hiện có. Tự quyết định các chi tiết triển khai thông thường trong phạm vi đã thống nhất.
- Ghi nhận các quyết định đã được chấp thuận; không yêu cầu duyệt lại cùng một việc. Thay đổi lớn về mục tiêu hoặc giao thức cần được trình bày rõ trước khi thực hiện.
- Khi được yêu cầu chỉ viết tài liệu hoặc một tệp cụ thể, hoàn thành đúng bước đó trước.
- Nếu sử dụng Superpowers, áp dụng skill phù hợp với công việc; yêu cầu trực tiếp của người dùng được ưu tiên so với quy trình trong skill.

## 3. Tổ chức repo

`D:\ProjectCV` là workspace cha chứa nhiều dự án. Gốc dự án hiện tại là `D:\ProjectCV\mvtec-anomaly-detection`. Các đường dẫn trong bảng dưới được tính từ gốc dự án này; mã, dữ liệu và tài liệu riêng của MVTec AD nằm trong thư mục dự án.

| Đường dẫn | Trách nhiệm |
| --- | --- |
| `src/mvtec_ad/` | Logic tái sử dụng, CLI, dữ liệu, đánh giá, lưu artifacts |
| `src/mvtec_ad/backends/` | Adapter Anomalib và backend native, cùng hợp đồng đầu ra |
| `src/mvtec_ad/native/` | Feature extraction, coreset và scoring tự cài đặt |
| `configs/` | Cấu hình có tên rõ theo backend và mức chạy |
| `tests/` | Kiểm tra thuật toán, dữ liệu và tích hợp có ý nghĩa |
| `notebooks/` | Khám phá dữ liệu, giải thích và chạy trên Kaggle/Colab |
| `docs/` | Hướng dẫn học, giao thức đánh giá và nội dung CV |
| `docs/superpowers/` | Thiết kế và kế hoạch triển khai |
| `reports/` | Báo cáo và hình minh họa được chọn để chia sẻ |
| `data/`, `results/`, `checkpoints/` | Dữ liệu và artifacts lớn, đưa vào `.gitignore` |

Đây là cấu trúc đích; kiểm tra filesystem trước khi coi một đường dẫn hoặc entrypoint là đã có. Notebook gọi lại logic trong `src/`, tránh tạo một pipeline độc lập khó kiểm chứng.

## 4. Môi trường và quy ước mã

- Môi trường đích ban đầu: Python 3.12 và `.venv` riêng. Kiểm tra Python, package và phần cứng thực tế trước khi cài đặt hoặc chọn thiết bị chạy.
- Dùng bản phát hành tương thích của Anomalib, PyTorch, torchvision và timm; khóa phiên bản sau khi kiểm tra môi trường thành công.
- Ghi phiên bản package và định danh/checksum trọng số pretrained vào metadata của run.
- Dùng `pathlib` và đường dẫn dữ liệu từ config/CLI; không hardcode đường dẫn tuyệt đối của một máy trong logic dùng chung.
- Giữ module nhỏ, trách nhiệm rõ, có type hints tại các giao diện chính. Tránh thêm framework hoặc abstraction khi chưa có nhu cầu.
- Dùng cấu hình cho category, seed, device, preprocessing, backbone, coreset ratio và output directory.
- Thiếu dữ liệu, thiếu trọng số, cấu hình sai hoặc hết bộ nhớ phải được báo rõ. Thay cấu hình để chạy được phải tạo run mới có metadata tương ứng.
- Kiểm tra tài liệu theo đúng phiên bản thư viện đã khóa khi dùng API; không mặc định ví dụ của nhánh mới nhất sẽ tương thích.

## 5. Dữ liệu và phòng tránh rò rỉ

- Giữ nguyên dữ liệu nguồn. Mỗi category có `train/good`, `test/<defect_type>` và `ground_truth/<defect_type>/*_mask.png`.
- Chỉ dùng `train/good` để fit. Không đưa ảnh test, nhãn lỗi hoặc mask test vào memory bank.
- Không dùng official test để chọn hyperparameter, early stopping, hiệu chỉnh điểm hoặc chọn ngưỡng phân loại.
- Với Anomalib, cấu hình rõ việc chia validation và postprocessing; tránh mặc định lấy test làm validation hoặc học ngưỡng trên test.
- Tạo manifest có đường dẫn tương đối, split, category, nhãn, mask, kích thước và checksum. Lưu hash manifest trong từng run.
- Ảnh good có mask bằng 0; ảnh lỗi phải có mask tương ứng. Báo lỗi khi thiếu mask, ảnh không đọc được hoặc cấu trúc sai.
- Biến đổi ảnh và mask cùng hình học. Ảnh resize bilinear có antialias; mask resize nearest-neighbor, giữ nhãn nhị phân.
- Không đưa toàn bộ dataset, checkpoint hoặc cache vào Git. Dẫn nguồn và giữ thông tin giấy phép dataset trong tài liệu.

## 6. Hai mức chạy và so sánh hai implementation

| Mức chạy | Cấu hình ban đầu | Cách sử dụng kết quả |
| --- | --- | --- |
| `smoke` | CPU, bottle, ResNet18, resize 128, không crop, tối đa 16 ảnh train, tập test nhỏ cố định, coreset 1% | Xác nhận đường chạy hoạt động |
| `reference` | WideResNet50-2 pretrained ImageNet, layer2/layer3, resize 256 rồi center crop 224, coreset 1%, FP32, seed 0 | Đánh giá toàn bộ official train/test theo category |

Full benchmark gồm 15 category: `bottle`, `cable`, `capsule`, `carpet`, `grid`, `hazelnut`, `leather`, `metal_nut`, `pill`, `screw`, `tile`, `toothbrush`, `transistor`, `wood`, `zipper`.

Để so sánh Anomalib và native, giữ cùng manifest, preprocessing, backbone/trọng số, layers, precision, coreset ratio và seed. Không resize hoặc normalize hai lần khi nối adapter với thư viện. Ghi rõ khác biệt về projection/sampling; không yêu cầu kết quả hai implementation giống hệt nhau.

Backend native tự viết pooling/ghép features, greedy k-center, exact nearest neighbor theo chunk, reweighting image score và tạo anomaly map. Có thể dùng PyTorch/timm cho CNN pretrained và scikit-learn cho random projection. Không gọi model, sampler hoặc scoring của Anomalib trong phần triển khai native; Anomalib có thể được dùng làm tham chiếu trong kiểm tra.

Kiểm tra khả năng chạy với CPU và tài nguyên thực tế trước. GPU trên Kaggle/Colab là lựa chọn cho benchmark nặng; việc khởi chạy trên tài khoản ngoài cần theo quyền truy cập hiện có và yêu cầu của người dùng.

## 7. Đánh giá và artifacts bắt buộc

- Dùng raw image scores và raw anomaly maps; điểm cao hơn có nghĩa là bất thường hơn.
- Chỉ số chính: **image AUROC** và **pixel AUROC** theo từng category. Pixel AUROC gồm pixel của cả ảnh good và ảnh lỗi.
- Với reference, pixel AUROC đo trên miền 224x224 sau resize/crop. Nêu rõ miền đánh giá và giới hạn của center crop trong báo cáo.
- Không normalize riêng từng anomaly map trước khi chấm AUROC. Chuẩn màu để hiển thị heatmap tách khỏi dữ liệu chấm điểm.
- Chỉ số không xác định ghi `null` kèm lý do. Không đổi thành 0 hoặc lặng lẽ bỏ qua khi tổng hợp.
- Macro mean chuẩn cần đủ 15 giá trị hợp lệ của chỉ số tương ứng. Kết quả chưa đủ ghi partial mean và coverage rõ ràng; không gộp raw score giữa các category để thay macro mean.
- Đo fit time và latency với phạm vi đo được công bố. So tốc độ trên cùng thiết bị, batch size và precision; đồng bộ GPU khi đo.

Mỗi run có ID/thư mục riêng, tránh ghi đè run cũ. Lưu ít nhất:

- `run.json`: config, backend, profile, seed, device, package versions, Git revision khi có, trọng số, manifest hash và trạng thái run.
- `predictions.csv`: category, đường dẫn ảnh, nhãn, raw score và đường dẫn anomaly map.
- Anomaly maps float32 dạng NumPy có geometry rõ ràng, ngoài ảnh heatmap minh họa.
- `metrics.json`/`metrics.csv`: AUROC, số mẫu, coverage, thời gian và dung lượng memory bank.
- Checkpoint hoặc memory bank cùng cấu hình đủ để nạp lại và suy luận.

## 8. Kiểm chứng trước khi báo hoàn thành

Chọn kiểm tra theo thay đổi thực tế. Những kiểm tra quan trọng khi triển khai gồm:

- Mapping ảnh/mask và biến đổi hình học; ảnh test không đi vào fit.
- Backbone giữ `eval`/không cập nhật gradient; features và preprocessing khớp cấu hình.
- Chunked nearest neighbor khớp brute-force trên ví dụ nhỏ.
- Coreset có kích thước đúng, không lặp index và tái lập theo seed.
- Scoring/reweighting khớp công thức và xử lý memory bank nhỏ.
- AUROC khớp ví dụ có thứ hạng biết trước; aggregation xử lý coverage và giá trị thiếu đúng.
- Save/load giữ kết quả trong dung sai số học đã nêu.
- Một đường chạy tích hợp nhỏ, rồi chạy dữ liệu MVTec thật khi có dữ liệu và môi trường.

Không thêm test chỉ để kiểm tra lại văn bản hoặc lặp nguyên implementation. Khi chỉ sửa tài liệu, đọc lại nội dung, đường dẫn và tính nhất quán là đủ. Khi sửa lỗi, tái hiện lỗi và xác nhận bản sửa bằng kiểm tra phù hợp.

Trong bàn giao, nói rõ đã thay đổi gì, đã chạy kiểm tra nào, kết quả quan sát được và phần nào còn chưa đo. Phân biệt kiểm tra fixture, smoke MVTec, reference một category và full benchmark 15 category.

## 9. Báo cáo và nội dung CV

- Viết báo cáo tiếng Việt từ artifacts của run; gồm cấu hình, phần cứng, kết quả theo lớp, coverage, heatmaps, phân tích lỗi và giới hạn.
- Khi chưa có số đo, ghi `pending` hoặc để placeholder có nhãn rõ. Kết quả trong paper nằm ở phần tham khảo riêng có nguồn.
- Phân biệt đóng góp: sử dụng Anomalib, tự xây pipeline đánh giá, tự cài đặt thành phần PatchCore và phân tích thực nghiệm.
- Mô tả dự án trong CV bằng tiếng Anh, dựa trên phần đã thực sự hoàn thành. Mỗi số liệu phải truy ngược được tới run/báo cáo.
- Không gọi bản sao notebook là thuật toán tự phát triển; mô tả đúng mức độ tái lập và phần tự cài đặt.
- Ưu tiên demo CLI nhận ảnh và xuất score/heatmap. Web app, API, mô hình thứ ba và triển khai cloud là phạm vi mở rộng, cần có yêu cầu tương ứng.

## 10. Tài liệu tham chiếu

- [Thiết kế dự án đã được chấp thuận](docs/superpowers/specs/2026-12-06-mvtec-ad-baselines-design.md).
- [MVTec AD chính thức](https://www.mvtec.com/research-teaching/datasets/mvtec-ad).
- [Bài báo PatchCore](https://arxiv.org/abs/2106.08265).
- [Implementation của tác giả PatchCore](https://github.com/amazon-science/patchcore-inspection).
- [Anomalib](https://github.com/open-edge-platform/anomalib).

Khi thay đổi giao thức, cập nhật thiết kế, cấu hình, hướng dẫn và metadata liên quan để các tài liệu tiếp tục nhất quán.
