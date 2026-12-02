# Asteroid Data Science Project

> Course: CSC17104 – Programming for Data Science  
> Dataset: Asteroid Dataset (Kaggle)  
> Dataset approval: Reported as approved by the instructor; retain the approval record if available.

## 1. Team

| Thành viên | MSSV | Phụ trách |
|---|---|---|
| Nguyễn Thành Nam | 24120386 | Q1, Q2 |
| Hồ Hữu Nghiêm | 24120390 | Q3, Q5 |
| Phùng Đức Tuấn Kiệt | 24120358 | Q4, Q6 |

## 2. Project overview

- **Topic:** Asteroids and their physical/orbital characteristics.
- **Main objective:** Use real-world asteroid data to investigate meaningful questions through data exploration, statistical analysis, visualization, and at least one machine-learning question.
- **Dataset page:** [Asteroid Dataset](https://www.kaggle.com/datasets/sakhawat18/asteroid-dataset), do Mir Sakhawat Hossain đăng trên Kaggle.
- **Original data source / collecting organization:** [NASA/JPL Small-Body Database](https://ssd-api.jpl.nasa.gov/doc/sbdb.html).
- **Giấy phép hiển thị trên Kaggle:** `Database: Open Database, Contents: © Original Authors`. Xem ghi chú giấy phép trên trang dữ liệu trước khi phân phối lại.
- **Phiên bản kiểm tra:** Kaggle v328, phát hành ngày 25/11/2026 và tải kiểm tra ngày 28/11/2026. File `dataset.csv` có 958.524 dòng và 45 cột. Đối chiếu mã SHA-256 dưới đây để xác nhận file dùng trong lần chạy cuối.
- **Phân tích công khai:** [Các notebook gắn với bộ dữ liệu trên Kaggle](https://www.kaggle.com/datasets/sakhawat18/asteroid-dataset/code). Các tài liệu nhóm sử dụng được ghi trong mục tài liệu tham khảo của từng notebook.

```text
SHA-256  022037701b45bf61f090078715d1318324189683400c10bc4aae8b71081b835e  dataset.csv
```

## 3. Research questions

Đồ án yêu cầu nhóm đặt ra 2 × n câu hỏi, trong đó n là số thành viên của nhóm. Ít nhất một câu hỏi phải được trả lời bằng mô hình học máy.

| Câu | Câu hỏi | Loại | Phụ trách | Tiêu chí | Notebook |
|---|---|---|---|---|---|
| Q1 | Hình dạng quỹ đạo liên hệ thế nào với MOID và tỷ lệ PHA khi xét theo lớp và độ nghiêng quỹ đạo? | Non-ML | Nam | D3, D4, D5, D6 | 02 |
| Q2 | Đường kính và suất phản chiếu thay đổi thế nào theo vùng quỹ đạo khi so các vật thể cùng khoảng độ sáng H? | Non-ML | Nam | D3, D4, D5, D6 | 02 |
| Q3 | Nhóm quỹ đạo nào có dữ liệu vật lý đầy đủ nhất trước và sau chuẩn hóa theo H? | Non-ML | Nghiêm | D2, D3, D4, D6 | 02 |
| Q4 | Ở cùng khoảng đường kính, nhóm C hay S có tỷ lệ bề mặt tối cao hơn? | Non-ML | Kiệt | D1, D2, D3, D4 | 02 |
| Q5 | Biết thêm quỹ đạo có giúp ước lượng đường kính chính xác hơn so với chỉ biết H? | ML | Nghiêm | — | 03 |
| Q6 | Độ sáng và quỹ đạo có giúp ước lượng chu kỳ tự quay và tìm các vật thể quay một vòng trong tối đa 8 giờ? | ML | Kiệt | — | 03 |

### Non-ML depth checklist

Mỗi câu hỏi không dùng học máy phải thể hiện rõ việc áp dụng ít nhất 2 tiêu chí. Xét chung, các câu hỏi này phải bao quát ít nhất 4 trong 6 tiêu chí sau:
- D1 – Kết hợp dữ liệu
- D2 – Định hình lại dữ liệu và xử lý yếu tố thời gian
- D3 – Tạo biến dẫn xuất
- D4 – Kiểm soát biến gây nhiễu
- D5 – Định lượng độ bất định
- D6 – Kiểm tra độ vững của kết quả
Danh sách yêu cầu cho câu hỏi học máy
- Xác định bài toán dự đoán, đối tượng sử dụng, biến mục tiêu và các đặc trưng có sẵn tại thời điểm dự đoán.
- Xác định và loại bỏ các cột gây rò rỉ dữ liệu.
- Chọn cách chia tập huấn luyện và tập kiểm thử phù hợp, chẳng hạn chia theo thời gian hoặc theo nhóm khi cần.
- So sánh ít nhất 2 mô hình học máy và 1 phương án cơ sở đơn giản.
- Đưa các bước tiền xử lý vào Pipeline của scikit-learn.
- Tinh chỉnh siêu tham số bằng kiểm định chéo, chỉ sử dụng tập huấn luyện.
- Chỉ đánh giá trên tập kiểm thử một lần và giải thích lý do chọn các chỉ số đánh giá.
- Phân tích sai số và diễn giải mô hình.

## 4. Repository structure

```text
project-name/
├── README.md
├── environment.yml
├── LLM_USAGE.md
├── .gitignore
├── data/
│   ├── external/
│   ├── raw/
│   └── processed/
├── src/
├── notebooks/
│   ├── 01_collection_exploration.ipynb
│   ├── 02_analysis.ipynb
│   └── 03_ml_question.ipynb
├── docs/
│   ├── TONIGHT_MEETING.md
│   ├── QUESTION_BANK_TEMPLATE.md
│   └── PROJECT_PLAN.md
└── slides.pdf
```

Large raw data files should not be committed to GitHub. Follow the dataset license and provide download instructions instead.

## 5. Usage Guide

### Bước 1. Cài môi trường

Chạy các lệnh sau từ thư mục gốc của repo:

```bash
conda env create -f environment.yml
conda activate asteroid-pds
python -m ipykernel install --user --name asteroid-pds --display-name "Python (asteroid-pds)"
```

Nếu đã tạo môi trường, chỉ cần chạy `conda activate asteroid-pds`.

### Bước 2. Đặt dữ liệu

1. Tải [Asteroid Dataset v328 trên Kaggle](https://www.kaggle.com/datasets/sakhawat18/asteroid-dataset/versions/328).
2. Giải nén và đặt file tại `data/raw/dataset.csv`.
3. Trên Linux hoặc WSL, dùng `sha256sum data/raw/dataset.csv` để đối chiếu với mã SHA-256 ở mục 2.

Dữ liệu NASA/JPL bổ sung cho Q4 và Q6 đã có trong [`data/external/`](data/external/README.md).

### Bước 3. Chạy notebook và xem kết quả

Mở repo trong VS Code có tiện ích Jupyter, hoặc chạy `jupyter lab` từ thư mục gốc. Chọn kernel **Python (asteroid-pds)** rồi chạy các notebook theo thứ tự dưới đây. Trong mỗi notebook, chạy các ô từ trên xuống.

| Thứ tự | Notebook | Kết quả |
|---|---|---|
| 1 | [Khám phá và tiền xử lý](notebooks/01_collection_exploration.ipynb) | Kiểm tra cấu trúc, tỷ lệ thiếu và dữ liệu sau làm sạch. Các bảng xuất ra nằm trong `data/processed/`. |
| 2 | [Phân tích Q1–Q4](notebooks/02_analysis.ipynb) | Xem bảng, biểu đồ và kết luận dưới tiêu đề từng câu hỏi. |
| 3 | [Học máy Q5–Q6](notebooks/03_ml_question.ipynb) | Xem sai số dự đoán đường kính và kết quả sàng lọc vật thể quay nhanh. |

Để đối chiếu dự đoán Q5 với đường kính thật theo từng bản ghi test, mở `data/processed/q5_test_predictions.csv` sau khi chạy Notebook 03.

## 6. Key findings

1. **Q1–Q2 — Đặc điểm quỹ đạo và tính chất vật lý.** Ở Q1, mối liên hệ giữa độ kéo dài quỹ đạo và khoảng cách tối thiểu giữa hai quỹ đạo (MOID) thay đổi theo lớp và độ nghiêng quỹ đạo. Chẳng hạn, ở nhóm MCA có độ nghiêng thấp, nhóm quỹ đạo kéo dài hơn có MOID trung vị thấp hơn **0,1048 AU**. Ở Q2, trong cả năm tầng độ sáng tuyệt đối `H` được xét, các vật thể ở vành đai ngoài có suất phản chiếu trung vị thấp hơn và đường kính trung vị lớn hơn các vật thể ở vành đai trong.
2. **Q3 — Độ đầy đủ của dữ liệu vật lý.** Trong sáu nhóm đủ mẫu, OMB có tỷ lệ bản ghi đủ cả đường kính và suất phản chiếu cao nhất trước chuẩn hóa (**26,35%**). Khi áp cùng một cơ cấu `H` cho mọi nhóm, APO đứng đầu (**27,06%**). APO vẫn đứng đầu khi thử chia `H` thành 4, 5 hoặc 6 tầng.
3. **Q4 — Suất phản chiếu theo nhóm phổ.** Trong ba khoảng đường kính đủ mẫu, nhóm C đều có tỷ lệ vật thể có suất phản chiếu dưới 0,10 cao hơn nhóm S. Chẳng hạn, với đường kính trên 10 đến 20 km, tỷ lệ là **77,50%** ở nhóm C và **1,25%** ở nhóm S.
4. **Q5 — Dự đoán đường kính.** Trên 26.409 bản ghi test, thêm thông tin quỹ đạo vào cây tăng cường làm MAE giảm từ **1,6491 xuống 1,1073 km**, tương đương **32,86%**. Với Ridge, MAE trên test đầy đủ tăng mạnh do một ca sai số lớn. Khi loại vật thể `2336756` khỏi tập chấm của cả hai mô hình, mức giảm MAE của cây tăng cường vẫn khoảng **33%**, còn Ridge giảm khoảng **1%**.
5. **Q6 — Sàng lọc vật thể quay nhanh.** Hồi quy tuyến tính có thêm đặc trưng từ K-Means chọn 1.458 vật thể trong tập test. Trong số được chọn, **68,0%** thực sự quay một vòng trong tối đa 8 giờ, so với **53,1%** kỳ vọng nếu chọn ngẫu nhiên. Danh sách này tìm được **27,5%** tổng số vật thể thực sự đạt ngưỡng.

Bảng chi tiết và biểu đồ nằm trong [Notebook 02](notebooks/02_analysis.ipynb) và [Notebook 03](notebooks/03_ml_question.ipynb).

## 7. Limitations and future work

- **Dữ liệu thiếu và độ đại diện.** Ở Q5, trung vị `H` của nhóm thiếu đường kính là **17,1**, cao hơn **15,2** ở nhóm có số đo. Sai số trên tập test được tính từ các vật thể có đường kính thật. Cần đánh giá bằng số đo mới để biết mô hình dự đoán chính xác đến đâu với nhóm hiện chưa có đường kính.
- **Phạm vi so sánh thống kê.** Q2 xét các vật thể có đủ số đo trong khoảng `11 ≤ H < 16`. Q3 và Q4 chỉ so sánh các nhóm hoặc khoảng đủ cỡ mẫu. Có thể thử mở rộng phạm vi `H`, thay đổi ngưỡng cỡ mẫu và kiểm tra xem kết luận có giữ nguyên không.
- **Độ nhạy với dự đoán sai lớn.** Một bản ghi có thể kéo MAE của Ridge B lên mạnh. Nên đọc MAE cùng trung vị sai số tuyệt đối (MedAE) và bảng sai số theo kích thước để hiểu cả trường hợp điển hình lẫn những ca sai lớn.
- **Đánh đổi khi sàng lọc.** Q6 tạo được danh sách có tỷ lệ chọn đúng cao hơn chọn ngẫu nhiên, nhưng còn bỏ sót nhiều vật thể quay nhanh. Hướng tiếp theo là so sánh các ngưỡng chọn để cân bằng tỷ lệ chọn đúng và tỷ lệ tìm được vật thể đạt điều kiện.

## 8. Individual Reflection

### Nguyễn Thành Nam — Q1, Q2

Tôi phụ trách phân tích mối liên hệ giữa quỹ đạo và MOID ở Q1, cũng như so sánh đường kính và suất phản chiếu giữa các vùng vành đai ở Q2. Khó khăn là các nhóm vật thể khác nhau về nhiều đặc điểm cùng lúc. Tôi xử lý bằng cách phân tầng theo lớp và độ nghiêng quỹ đạo ở Q1, rồi so sánh hai vành đai trong từng tầng `H` ở Q2. Qua hai câu này, tôi học được cách giới hạn kết luận theo phạm vi dữ liệu đã phân tích và trình bày độ bất định bằng khoảng tin cậy.

### Hồ Hữu Nghiêm — Q3, Q5

Tôi phụ trách chuẩn hóa tỷ lệ đầy đủ theo `H` ở Q3 và so sánh hai bộ đầu vào dự đoán đường kính ở Q5. Khó khăn ở Q3 là tỷ lệ thô chịu ảnh hưởng bởi cơ cấu `H` riêng của từng nhóm. Tôi áp cùng bộ trọng số để so sánh các nhóm trên cùng cơ cấu. Ở Q5, một ca sai lớn làm MAE của Ridge B tăng mạnh, nên tôi đối chiếu MAE với MedAE và tính lại sai số trên cùng tập test đã loại ca đó. Tôi dùng ChatGPT để làm rõ cách đọc bootstrap, phân biệt MAE với bias và sắp xếp phần giải thích trong notebook.

### Phùng Đức Tuấn Kiệt — Q4, Q6

Tôi phụ trách ghép dữ liệu NASA/JPL để so sánh suất phản chiếu theo nhóm phổ ở Q4 và xây dựng mô hình sàng lọc vật thể quay nhanh ở Q6. Ở Q4, tôi kiểm tra khóa ghép và chỉ so sánh những khoảng đường kính có đủ mẫu C và S. Qua Q6, tôi học được rằng một danh sách có tỷ lệ chọn đúng cao vẫn có thể bỏ sót nhiều vật thể đạt điều kiện. Tôi dùng ChatGPT để trao đổi về cách tổ chức phân tích Q4 và cách so sánh các mô hình ở Q6.

Các lần sử dụng LLM của nhóm được ghi trong [LLM_USAGE.md](LLM_USAGE.md).
## 9. References

- Kaggle dataset: https://www.kaggle.com/datasets/sakhawat18/asteroid-dataset
- [NASA/JPL Small-Body Database API](https://ssd-api.jpl.nasa.gov/doc/sbdb.html) và [định nghĩa các trường dữ liệu](https://ssd-api.jpl.nasa.gov/doc/sbdb_query.html).
- [NASA/JPL CNEOS – Phân loại NEO và PHA](https://cneos.jpl.nasa.gov/about/neo_groups.html) và [quan hệ giữa H, albedo và đường kính](https://cneos.jpl.nasa.gov/tools/ast_size_est.html).
- [Bản chụp dữ liệu bổ sung cho Q4 và Q6](data/external/README.md).
- [Stroke-Prediction-Analysis](https://github.com/Ddyln/Stroke-Prediction-Analysis), tài liệu tham khảo bố cục đánh giá mô hình được ghi ở Q5.
