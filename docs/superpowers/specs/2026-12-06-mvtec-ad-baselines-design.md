# Thiết kế dự án: Industrial Visual Anomaly Detection on MVTec AD

Ngày: 2026-12-06  
Trạng thái: Người dùng đã chấp thuận hướng thiết kế ngày 2026-12-06 và yêu cầu bước đầu tiên là viết `Agent.md` cho dự án. Việc triển khai tiếp theo theo phạm vi người dùng yêu cầu.

Builder check: Một reviewer độc lập đã đọc bản thiết kế và kết luận “nothing important left”; chưa có câu hỏi quan trọng cần người dùng bổ sung để lập kế hoạch. Kết luận này không thay thế việc người dùng duyệt thiết kế.

Cập nhật tổ chức thư mục theo yêu cầu người dùng: `D:\ProjectCV` là workspace cha cho nhiều dự án; toàn bộ dự án này nằm trong `D:\ProjectCV\mvtec-anomaly-detection`.

## 1. Mục đích và phạm vi đã thống nhất

Người dùng muốn được hướng dẫn xây dựng repo cho bài toán phát hiện và khoanh vùng bất thường trên MVTec AD, có baseline, báo cáo đánh giá, và nội dung dự án để đưa vào CV. Khi được hỏi giữa dùng Anomalib và tự cài đặt bằng PyTorch, người dùng chọn **cả hai**.

Thứ tự thực hiện được đề xuất: hoàn thành baseline Anomalib và báo cáo đầu tiên, sau đó tự cài đặt PatchCore và so sánh trên cùng giao thức. Trong quá trình làm, tài liệu giải thích từng bước để người dùng hiểu và có thể trình bày lại khi phỏng vấn.

Các chi tiết trong tài liệu là đề xuất kỹ thuật của người thiết kế, thuộc hướng thiết kế đã được người dùng chấp thuận; không phải các tùy chọn do người dùng chỉ định riêng. “CV” được hiểu là hồ sơ ứng tuyển/portfolio; chưa giả định vị trí ứng tuyển, kinh nghiệm hay thông tin cá nhân cụ thể.

## 2. Bài toán và đầu ra

- Học riêng cho từng category từ các ảnh `train/good`.
- Với ảnh mới, trả về một điểm bất thường ở mức ảnh và một bản đồ bất thường ở mức pixel.
- Mô hình dùng CNN pretrained, giữ cố định trọng số khi fit memory bank. Bản PyTorch tự viết lại phần thuật toán PatchCore, không huấn luyện CNN từ đầu.
- Phiên bản đầu chấm điểm xếp hạng bằng AUROC; không cần chọn ngưỡng phân loại good/defect để tính chỉ số này.
- Đánh giá image AUROC, pixel AUROC, thời gian fit, thời gian suy luận và dung lượng memory bank.

Các đầu ra được kiểm chứng độc lập: repo chạy lại được, baseline Anomalib, bản PyTorch tự cài đặt, dữ liệu kết quả có nguồn gốc, báo cáo tiếng Việt và gợi ý mô tả dự án bằng tiếng Anh trong CV.

## 3. Các hướng đã cân nhắc

| Hướng | Lợi ích | Đánh đổi | Quyết định |
| --- | --- | --- | --- |
| Anomalib | Có implementation tham chiếu; tập trung sớm vào dữ liệu và đánh giá | Phần thuật toán do thư viện cung cấp | Làm trước |
| Tự cài đặt PatchCore bằng PyTorch | Học và chứng minh hiểu thuật toán; kiểm soát từng bước | Cần kiểm tra tính đúng đắn và giải thích khác biệt | Làm sau, trong cùng repo |

Không mở rộng sang mô hình thứ ba ở phiên bản đầu. Thành công được đánh giá bằng pipeline đúng và kết quả đo thực tế, không lấy một mức AUROC trong bài báo làm điều kiện bắt buộc.

## 4. Hiện trạng và môi trường đề xuất

Tại thời điểm khảo sát ban đầu, workspace cha `D:\ProjectCV` trống, chưa phải Git repo, không có dữ liệu hoặc trọng số pretrained. Sau đó khung dự án được tạo và chuyển vào `D:\ProjectCV\mvtec-anomaly-detection` theo yêu cầu người dùng. Máy có Git, Python 3.14 và pip; tại thời điểm khảo sát chưa có PyTorch hoặc các thư viện xử lý ảnh. Không tìm thấy `nvidia-smi`, và truy vấn thông tin GPU qua CIM bị từ chối; vì vậy chưa xác nhận được GPU.

Đề xuất môi trường phát triển Python 3.12 trong `.venv` riêng sau khi thiết kế được duyệt. Chọn bản Anomalib đã phát hành và các phiên bản tương thích của torch, torchvision, timm; khóa phiên bản sau khi resolver và kiểm tra import chạy thành công. Không phụ thuộc nhánh `main` di động của thư viện.

Hỗ trợ hai mức chạy, tách kết quả rõ ràng:

| Mức chạy | Cấu hình ban đầu | Mục đích |
| --- | --- | --- |
| `smoke` | CPU, `bottle`, ResNet18, resize 128, không crop, tối đa 16 ảnh train và một tập test nhỏ cố định, coreset 1% | Kiểm tra pipeline end-to-end, không dùng để công bố kết quả chuẩn 15 lớp |
| `reference` | WideResNet50-2 pretrained ImageNet, layer2/layer3, resize 256 rồi center crop 224, coreset 1%, FP32, seed 0 | Đánh giá toàn bộ tập train/test chính thức của từng lớp |

Full benchmark ưu tiên GPU trên máy có sẵn hoặc notebook Kaggle/Colab chạy thủ công bởi người dùng; Kaggle là môi trường notebook được đề xuất cho baseline đầu tiên trong trao đổi tiếp theo. Không giả định có quyền truy cập tài khoản hoặc dịch vụ trả phí. CPU vẫn có thể được chọn, với thời gian và bộ nhớ được đo thực tế. Hạ cấu hình vì giới hạn tài nguyên phải tạo run mới với tên riêng, không thay âm thầm cấu hình reference.

## 5. Cấu trúc repo dự kiến

```text
mvtec-anomaly-detection/
  README.md
  pyproject.toml
  requirements.lock.txt
  .gitignore
  configs/
    anomalib_smoke.yaml
    anomalib_reference.yaml
    native_smoke.yaml
    native_reference.yaml
  src/mvtec_ad/
    cli.py
    config.py
    data.py
    manifests.py
    backends/
      anomalib_backend.py
      native_backend.py
    native/
      features.py
      coreset.py
      patchcore.py
    evaluation.py
    artifacts.py
    visualization.py
    reporting.py
  notebooks/
    01_understand_data.ipynb
    02_run_on_kaggle.ipynb
  tests/
  docs/
    learning-guide.md
    evaluation-protocol.md
    cv-project.md
    superpowers/specs/
    superpowers/plans/
  reports/
    figures/
    baseline-report.md
  results/                 # gitignored; du lieu cua tung run
  checkpoints/             # gitignored
  data/                    # gitignored; du lieu goc ben ngoai Git
```

`D:\ProjectCV\mvtec-anomaly-detection` là gốc dự án, tương ứng với sơ đồ trên. `D:\ProjectCV` là workspace cha chứa nhiều dự án; README và AGENTS.md ở workspace chỉ làm nhiệm vụ chỉ mục và hướng dẫn chung. Các đường dẫn triển khai trong tài liệu được tính từ gốc dự án MVTec AD. Chưa khởi tạo Git hoặc tạo/publish repo trên GitHub; tài liệu này chưa được commit.

Giữ notebook cho giải thích và chạy tương tác; logic tái sử dụng nằm trong `src/`. README có mục tiêu, ảnh minh họa, quickstart, lệnh tái lập, bảng kết quả, giới hạn và trích dẫn. README phân biệt rõ phần dùng thư viện với phần tự cài đặt.

## 6. Dữ liệu và giao thức đánh giá dùng chung

1. Đọc MVTec AD gốc qua đường dẫn cấu hình; không thay đổi dữ liệu nguồn. Cấu trúc mỗi category gồm `train/good`, `test/<defect_type>` và `ground_truth/<defect_type>/*_mask.png`.
2. Bước kiểm tra dữ liệu tạo manifest với đường dẫn tương đối, split, category, defect type, image label, mask path, kích thước và SHA-256 file. Ảnh `test/good` có mask bằng 0; ảnh lỗi phải có mask tương ứng. Thiếu mask, ảnh hỏng hoặc cấu trúc sai phải báo lỗi rõ.
3. Manifest test là toàn bộ official test cho reference. Manifest smoke là tập con cố định, có cả good và anomalous nếu category có đủ mẫu; các chỉ số của nó chỉ mang ý nghĩa kiểm tra đường chạy.
4. Cùng một manifest và phép biến đổi được cấp cho hai backend. Ảnh RGB được đổi về float [0,1], resize bilinear có antialias, crop theo cấu hình và normalize ImageNet. Mask resize nearest-neighbor, crop đồng bộ, giữ nhãn nhị phân. Mask không normalize.
5. Ở cấu hình reference, pixel AUROC được tính trên miền 224x224 sau resize/crop; image label vẫn theo nhãn ảnh gốc. Báo cáo nêu rõ center crop có thể loại một phần khuyết tật gần biên. Không tuyên bố kết quả là đánh giá ở độ phân giải gốc.
6. Không dùng official test cho lựa chọn hyperparameter, early stopping, calibration hoặc ngưỡng F1. Backend Anomalib tắt validation dùng chung test và postprocessor học ngưỡng; dùng raw score/map cho bộ đánh giá chung. Fit chỉ dùng official train/good.
7. Mỗi category có model/memory bank riêng. Tính image AUROC trên mọi ảnh test của category. Tính pixel AUROC trên mọi pixel của tất cả ảnh test, gồm cả ảnh good. Chỉ số không xác định khi chỉ có một nhãn được ghi `null` cùng lý do, không đổi thành 0.
8. Khi đủ 15 category, tính macro mean của 15 AUROC theo từng loại, không gộp raw score khác thang đo giữa các category. Khi thiếu category, chỉ hiển thị partial mean và coverage `N/15`.
9. Reference đầu tiên chạy seed 0. Chạy nhiều seed và thí nghiệm thay hyperparameter là phần mở rộng sau khi baseline được chốt; nếu dùng test cho khám phá thì ghi đó là kết quả khám phá, không mô tả là kiểm chứng độc lập.

Danh sách category chuẩn: bottle, cable, capsule, carpet, grid, hazelnut, leather, metal_nut, pill, screw, tile, toothbrush, transistor, wood, zipper.

## 7. Hai backend và mức độ tương đương

### 7.1. Backend Anomalib

- Dùng implementation `Patchcore` của Anomalib đã khóa phiên bản.
- Dùng manifest, preprocessing và evaluator dùng chung của repo; adapter chuyển dữ liệu/đầu ra sang định dạng thư viện. Không dựa vào mặc định chia validation của datamodule MVTec.
- Chỉ fit memory bank từ train/good. Xuất raw image score, raw anomaly map, checkpoint và metadata.
- Kiểm tra không resize/normalize ảnh hai lần khi nối pipeline chung với preprocessor trong thư viện.

### 7.2. Backend PyTorch tự cài đặt

Tự viết các bước sau, không gọi model, sampler hoặc scoring của Anomalib trong mã triển khai native:

1. Trích xuất đặc trưng CNN cố định bằng PyTorch/timm; dùng cùng backbone, pretrained weight và feature layers với backend tham chiếu. Ghi model identifier, pretrained configuration và checksum trọng số vào metadata.
2. Average pooling 3x3, stride 1, padding 1 tại các feature maps; nội suy bilinear feature layer sâu về lưới layer nông, `align_corners=False`; nối theo chiều channel để tạo patch embeddings.
3. Xây memory bank bằng greedy k-center trên đặc trưng đã chiếu ngẫu nhiên, sau đó lưu đặc trưng gốc tại các chỉ số được chọn. Kích thước coreset là `max(1, floor(ratio * N))`; không chọn lặp index. Seed và cấu hình projection được ghi lại. Có thể dùng scikit-learn cho sparse random projection; phần k-center và cập nhật khoảng cách phải tự viết. Giữ chênh lệch projection so với Anomalib như một yếu tố cần công bố.
4. Tìm exact nearest neighbor bằng khoảng cách Euclidean, chia chunk theo cả query và memory bank để không cấp phát ma trận khoảng cách toàn bộ. Không dùng FAISS ở phiên bản đầu.
5. Dựng điểm ảnh ban đầu từ khoảng cách tới normal patch gần nhất. Image score dùng patch có khoảng cách lớn nhất và cơ chế reweighting với 9 láng giềng của memory patch tương ứng theo PatchCore. Khi memory bank nhỏ hơn 9, dùng số láng giềng hiện có; xử lý trường hợp chỉ có 1 bằng raw maximum distance.
6. Nội suy patch distance map lên kích thước ảnh đầu vào và làm mượt Gaussian sigma 4 pixel. Không normalize riêng từng ảnh trước khi chấm AUROC; chuẩn màu minh họa chỉ phục vụ hiển thị.
7. Lưu/load memory bank, cấu hình và thông tin trọng số; suy luận sau reload phải giữ kết quả trong sai số số học đã xác định.

Phiên bản học từng bước có thể kiểm tra raw 1-NN trước khi thêm coreset/reweighting. Chỉ bản có đủ các bước trên được gắn tên native PatchCore hoàn chỉnh; các mốc trung gian được ghi là biến thể để học.

### 7.3. So sánh công bằng

Cùng manifest, geometry, normalization, pretrained backbone/weights, feature layers, coreset ratio, precision, score convention và seed. Coreset cụ thể có thể khác vì projection/sampling; không yêu cầu hai run có AUROC bằng nhau hoặc khớp bài báo.

Kiểm tra tương đương từng thành phần bằng tensor nhỏ cố định, shared memory bank và cùng patch embeddings để tách lỗi scoring khỏi khác biệt chọn coreset. Mọi khác biệt thuật toán còn lại phải có trong báo cáo. Nếu adapter không thể bảo đảm một yếu tố, dừng phép so sánh tương đương tại đó và nêu lý do, không lặng lẽ đổi cấu hình.

## 8. CLI và hợp đồng kết quả

Các nhóm lệnh dự kiến: `check-data`, `fit`, `evaluate`, `predict`, `report`. Các đối số chung gồm config, data root, category hoặc all, output directory, seed và device. Cú pháp chính xác và cách chia module được để cho người triển khai lựa chọn.

Mỗi run có thư mục riêng, không ghi đè kết quả cũ mặc định. Backend trả về cùng hợp đồng:

- `run.json`: run ID, backend, profile, config đầy đủ, versions, Git revision khi có, device, pretrained weight ID/hash, seed, manifest hash, trạng thái từng category và thời điểm.
- `predictions.csv`: category, relative image path, label, raw image score, đường dẫn anomaly map và mask tham chiếu.
- Anomaly maps float32 có geometry được ghi rõ, lưu trong file NumPy; không chỉ lưu PNG màu.
- `metrics.json` và `metrics.csv`: số ảnh good/defect, số train, image AUROC, pixel AUROC, thời gian fit, latency và memory bank size theo category, coverage và macro mean khi đủ lớp.
- Checkpoint/memory bank và ảnh minh họa good/defect/error cases.

Latency chính đo phần model forward trên batch size 1, bỏ bước đọc file/ghi ảnh; warm-up 5 ảnh, đồng bộ GPU trước/sau đo, ghi median và p95 trên các ảnh test còn lại. Nếu số ảnh không đủ warm-up và đo thì đánh dấu latency chưa đủ dữ liệu. Fit time gồm trích xuất đặc trưng và chọn coreset, không gồm tải dataset/trọng số. Report ghi rõ phạm vi đo; không so tốc độ trên hai thiết bị khác nhau như kết luận về thuật toán.

Lỗi tải dữ liệu/trọng số, thiếu thư viện, cấu hình không hợp lệ hoặc thiếu bộ nhớ phải trả mã lỗi và hướng khắc phục; không chuyển sang trọng số random hoặc giảm dữ liệu ngầm. Những thay đổi cấu hình cần thiết tạo run khác có metadata tương ứng.

## 9. Báo cáo, hướng dẫn học và CV

`reports/baseline-report.md` do script tạo từ run thực tế và có phần phân tích do người dùng/người hướng dẫn bổ sung. Nội dung gồm bài toán, dữ liệu/splits, phương pháp, cấu hình, phần cứng, bảng theo lớp, coverage, heatmaps, lỗi thường gặp và giới hạn. Kết quả công bố trong paper nếu dẫn lại nằm ở bảng tham khảo riêng có nguồn, không điền vào cột kết quả của repo.

Trong khi chưa chạy có dữ liệu, báo cáo ở trạng thái chưa đo, ô kết quả để trống hoặc `pending`. Báo cáo đầu tiên có thể là bottle; báo cáo tổng 15 lớp chỉ được đánh dấu hoàn thành khi đủ 15 lớp. Bộ báo cáo thứ hai so sánh Anomalib và native trên các lớp đã thực sự chạy, nêu coverage của mỗi backend.

`docs/learning-guide.md` giải thích theo thứ tự: cấu trúc MVTec, CNN/pretrained features, patches/memory bank, coreset/nearest neighbor, heatmap, AUROC, cách đọc lỗi và tái lập thực nghiệm. Mỗi mốc có lệnh chạy, đầu ra cần thấy và câu hỏi tự kiểm tra; tránh yêu cầu người học chỉ sao chép notebook.

`docs/cv-project.md` chứa tên dự án, mô tả đóng góp, link repo để người dùng điền và 2–3 mẫu bullet tiếng Anh. Phân biệt “used Anomalib” và “implemented PatchCore components”. Các số liệu chỉ lấy từ run và liên kết tới báo cáo. Khi chưa có số đo, dùng placeholder ghi rõ; không viết như thành tích đã đạt. Chưa tạo toàn bộ CV cá nhân ở giai đoạn này.

Ví dụ định hướng sau khi có kết quả: “Built a reproducible visual anomaly detection pipeline on MVTec AD using PyTorch and Anomalib; evaluated image- and pixel-level AUROC across [N] categories.”

Một demo CLI nhận ảnh, trả score và heatmap là đủ cho phiên bản đầu. Web app, API server, Docker, triển khai cloud và tối ưu edge nằm ngoài phạm vi hiện tại.

## 10. Mốc bàn giao và tiêu chí hoàn thành

1. **Repo và dữ liệu:** môi trường khóa được dependency; hướng dẫn setup Windows/Kaggle (Colab có thể bổ sung khi cần); manifest và kiểm tra ảnh/mask hoạt động. Nếu chưa có dữ liệu thì ghi rõ, không lấy smoke giả lập làm kết quả MVTec.
2. **Baseline Anomalib:** chạy smoke, sau đó reference bottle khi có dữ liệu; tạo checkpoint, scores, maps và báo cáo đầu tiên.
3. **Đánh giá rộng:** cùng CLI chạy từng lớp hoặc toàn bộ 15 lớp; report coverage chính xác và không công bố macro 15 lớp khi còn thiếu.
4. **Native PatchCore:** xây từng thành phần kèm kiểm chứng, chạy smoke/reference bottle, rồi cùng giao thức cho các lớp còn lại.
5. **So sánh và portfolio:** bảng kết quả hai implementation từ run thực tế, phân tích khác biệt/lỗi, README và nội dung CV có bằng chứng.

Không gộp việc chuẩn bị mã chạy với việc đã hoàn thành full benchmark. Nếu tài nguyên/dataset chưa đủ, bàn giao được mã, hướng dẫn và trạng thái phần còn thiếu; mục tiêu báo cáo hiệu năng vẫn còn mở.

## 11. Kiểm chứng cần thiết

Kiểm tra có ý nghĩa cho phần tính toán và giao thức: ảnh/mask khớp geometry; normal mask đúng bằng 0; test không đi vào fit; chunked nearest neighbor khớp brute-force; coreset không trùng, đúng kích thước và lặp lại được với seed; scoring/reweighting khớp công thức; feature extraction giữ backbone eval/no-grad; AUROC khớp một ví dụ có thứ hạng đã biết; save/load giữ đầu ra; evaluator không gọi macro đủ 15 khi coverage còn thiếu.

Kiểm tra tích hợp gồm một fixture nhỏ để xác nhận đường chạy và một lần chạy MVTec thật khi có dữ liệu. Kiểm tra so sánh với Anomalib chỉ dùng trong test/reference, không biến thành dependency thuật toán của backend native. Thành công kiểm tra fixture không được mô tả là đã đánh giá MVTec.

## 12. Phần để người triển khai quyết định

- Bản phát hành dependency tương thích và định dạng lock phù hợp sau khi thử môi trường Python 3.12.
- Tên chính xác của entrypoint, schema config, cấu trúc test và cách cache features.
- Chunk sizes, batching, vị trí CPU/GPU của tensor và cách giải phóng bộ nhớ, miễn không âm thầm đổi thuật toán/dữ liệu đã cấu hình.
- Chi tiết biểu đồ/tài liệu và phép dung sai kiểm tra số học, có giải thích trong test.
- Cách tổ chức checkpoint và việc tránh ghi lại trọng số pretrained đã có trong cache, miễn reload tái lập được.

Chưa được phép publish lên GitHub, tải dịch vụ trả phí hoặc ghi số liệu thành tích chưa có. Các việc đó không cần thiết cho thiết kế/triển khai local đã đề xuất.

## 13. Nguồn tham chiếu

- MVTec AD: https://www.mvtec.com/research-teaching/datasets/mvtec-ad
- PatchCore paper: https://arxiv.org/abs/2106.08265
- Implementation của tác giả: https://github.com/amazon-science/patchcore-inspection
- Anomalib: https://github.com/open-edge-platform/anomalib
- Anomalib PatchCore documentation: https://anomalib.readthedocs.io/en/latest/markdown/guides/reference/models/image/patchcore.html

Tài liệu online hiện tại được dùng để thiết kế; lúc triển khai cần đối chiếu với đúng phiên bản được khóa.
