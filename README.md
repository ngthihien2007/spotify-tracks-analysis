# AIS1401 - Bài Tập Lớn - Lập trình khoa học dữ liệu

## Đề tài

Phân tích mối liên hệ giữa đặc trưng âm thanh, thể loại và mức độ phổ biến của bài hát trên Spotify.

## Thành viên

| STT | Mã SV | Họ tên | Vai trò |
|---|---|---|---|
| 01 | A54787 | Vũ Mạnh Hùng | Người 3 – Trực quan hóa và thuyết trình |
| 02 | A53069 | Nguyễn Thị Hiền | Người 2 – Truy vấn và phân tích dữ liệu |
| 03 | A53832 | Vũ Thanh Thảo | Người 1 – Chuẩn bị dữ liệu và quản lý GitHub |

## Phân công

**Người 1 – Vũ Thanh Thảo: Chuẩn bị dữ liệu và quản lý GitHub**
- Tạo repository, đọc và giới thiệu dữ liệu (kích thước, kiểu dữ liệu, thống kê cơ bản).
- Kiểm tra và xử lý dữ liệu thiếu, trùng lặp, sai kiểu, ngoại lệ; kiểm tra `track_id` thuộc nhiều thể loại.
- Tạo `duration_min`, `popularity_group`, `duration_group`, `energy_group`; xuất dữ liệu đã xử lý.
- Viết README, trang 1–2 báo cáo.
- Bàn giao: `notebooks/01_preprocessing.ipynb`, `data/processed/spotify_cleaned.csv`, `data/processed/spotify_genres.csv`, `README.md`, `requirements.txt`.

**Người 2 – Nguyễn Thị Hiền: Truy vấn và phân tích dữ liệu**
- Trả lời 12 câu hỏi phân tích bằng lọc, sắp xếp, phân nhóm, tổng hợp, bảng pivot và tương quan.
- Đối chiếu số liệu giữa notebook, biểu đồ, báo cáo và slide; viết trang 3–4 báo cáo.
- Bàn giao: `notebooks/02_analysis.ipynb`, thư mục `results/`.

**Người 3 – Vũ Mạnh Hùng: Trực quan hóa và thuyết trình**
- Vẽ 8 biểu đồ có tiêu đề, nhãn và nhận xét; tổng hợp phát hiện, đề xuất, hạn chế.
- Ghép slide, viết trang 5–6 báo cáo.
- Bàn giao: `notebooks/03_visualization.ipynb`, thư mục `charts/`, `reports/Presentation.pptx`.

## Nguồn dữ liệu

- **Spotify Tracks Dataset** trên Kaggle: <https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset>
- Tệp sử dụng: `dataset.csv` (114.000 dòng × 21 cột, 114 thể loại).
- Dữ liệu đã xử lý: `data/processed/spotify_cleaned.csv` (mỗi bài hát một dòng) và `data/processed/spotify_genres.csv` (mỗi cặp bài hát – thể loại một dòng), tạo ra từ `01_preprocessing.ipynb`.

## Hướng dẫn chạy

1. Cài Python 3.10 trở lên, sau đó cài thư viện:
   ```bash
   pip install -r requirements.txt
   ```
2. Tải `dataset.csv` từ Kaggle và đặt vào `data/raw/dataset.csv`.
3. Mở thư mục repo bằng VS Code hoặc Jupyter, chạy lần lượt từ đầu (Restart & Run All):
   1. `notebooks/01_preprocessing.ipynb`: tạo dữ liệu đã xử lý trong `data/processed/`
   2. `notebooks/02_analysis.ipynb`
   3. `notebooks/03_visualization.ipynb`

## Báo cáo tương tác với Power BI

Nhóm sử dụng Microsoft Power BI để xây dựng báo cáo tương tác, trực quan hóa kết quả phân tích và hỗ trợ khám phá dữ liệu Spotify thông qua các bộ lọc.

- [Xem báo cáo Power BI trực tuyến](https://app.powerbi.com/links/wKAdM3WJa-?ctid=fc0bdaaf-292e-45cc-b51f-872867f9c981&pbi_source=linkShare)
- [Tải file Power BI (.pbix)](powerbi/Spotify%20Analysis%20-%20Genre%2C%20Audio%20%26%20Popularity.pbix)
