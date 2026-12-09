# 🚍 Vexere Bus Trip Analytics — ETL Pipeline & ML Clustering

> Hệ thống ETL end-to-end bằng Python (Selenium, BeautifulSoup4, Pandas) tự động thu thập, làm sạch và chuẩn hóa dữ liệu chuyến xe khách từ Vexere.com qua 24 tuyến để lưu trữ vào PostgreSQL. Dữ liệu sau xử lý được dùng cho phân tích khám phá (EDA), báo cáo Power BI và huấn luyện mô hình phân cụm không giám sát KMeans (`K=3`) phục vụ phân khúc chuyến xe trên ứng dụng Streamlit.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-Automation-43B02A?logo=selenium&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.1.4-150458?logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-5--Table_Schema-336791?logo=postgresql&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3.2-F7931E?logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Demo_App-FF4B4B?logo=streamlit&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?logo=powerbi&logoColor=black)

> `TODO:` Xác nhận và bổ sung file `LICENSE` chính thức cho repository (hiện chưa có file `LICENSE` trong repo).

---

## 1. Bài toán & Giá trị mang lại

### Vấn đề cần giải quyết
- Dữ liệu chuyến xe khách liên tỉnh trên Vexere.com được render động bằng JavaScript (DOM lồng nhau, các tiêu chí đánh giá chi tiết nằm trong modal/drawer phải click từng chuyến mới tải được).
- Thiếu tập dữ liệu lịch sử có cấu trúc theo thời gian để theo dõi giá vé, mức giảm giá, lịch trình và chất lượng phục vụ giữa các nhà xe trên từng tuyến.

### Giá trị phân tích & nghiệp vụ
- **Thu thập dữ liệu có hệ thống**: Lấy snapshot hằng ngày trên **24 tuyến** từ 3 trung tâm xuất phát lớn (`Sài Gòn`, `Hà Nội`, `Đà Nẵng`) gồm giá gốc, giá khuyến mãi, giờ khởi hành/đến, loại điểm đón/trả, số ghế và 8 chỉ số đánh giá (1 tổng thể + 7 tiêu chí chi tiết).
- **Lưu trữ chuẩn hóa**: Thiết kế CSDL quan hệ 5 bảng trong PostgreSQL (`src/sql/schema.sql`), tách lịch sử đánh giá nhà xe theo `crawl_date` (`company_route_ratings`) khỏi danh sách chuyến xe (`trips`).
- **Phân khúc giá trị bằng ML**: Áp dụng feature engineering (`wilson_score`, `log_price`, `fairness_index`, `trust_score`, `service_score`) và thuật toán `KMeans (K=3)` để phân tách chuyến xe thành 3 phân khúc rõ rệt:
  - **Ngon - Bổ - Rẻ**: Giá hợp lý, độ tin cậy và chất lượng dịch vụ ổn định.
  - **Giá ảo - Chất lượng thấp**: Giá cao hơn mặt bằng nhưng mức độ hài lòng thấp.
  - **Cao cấp - Đáng tiền**: Phân khúc giá cao đi kèm trải nghiệm và độ tin cậy cao.

---

## 2. Kiến trúc Pipeline

> **Lưu ý kiến trúc hiện tại**: Pipeline nạp dữ liệu đã làm sạch vào PostgreSQL, đồng thời lưu file CSV tại `data/processed/`. Các thành phần `notebooks/EDA.ipynb`, `src/ml/modeling.ipynb` và `demo/app.py` hiện đang đọc trực tiếp từ `data/processed/*.csv` thay vì truy vấn PostgreSQL.

```mermaid
flowchart TD
    SRC1["routes.json (24 tuyến / 3 hubs)"] --> EXT
    SRC2["Vexere.com (Web DOM)"] --> EXT

    subgraph EXT["1. EXTRACT (main.py -> src/extract)"]
        E1["crawling.py: create_driver(headless=False)"] --> E2["trip_actions.py: filter + Load More (max_click=6)"]
        E2 --> E3["trip_actions.py: click modal rating từng chuyến"]
        E3 --> E4["trip_parser.py: BeautifulSoup parse HTML"]
    end

    EXT --> RAW["data/raw/YYYY_MM_DD_raw.csv (22 cột)"]
    RAW --> TRN

    subgraph TRN["2. TRANSFORM (src/transform/cleaning)"]
        T1["cleaning.py: clean_vexere orchestrator"] --> T2["bus_info_cleaner & location_cleaner"]
        T2 --> T3["schedule_price_cleaner & rating_cleaner"]
        T3 --> T4["filter_logic + fillna(median) + dropna + drop_duplicates"]
    end

    TRN --> PROC["data/processed/YYYY_MM_DD_cleaned.csv (21 cột)"]

    PROC --> LOD
    PROC --> ANA

    subgraph LOD["3. LOAD (src/load & src/database)"]
        L1["loading.py: insert_trips_from_dataframe"] --> L2["db_manager.py: DatabaseManager (psycopg2)"]
        L2 --> PG[("PostgreSQL: vexere_db (5 bảng)")]
    end

    subgraph ANA["4. ANALYTICS, ML & SERVING (đọc từ CSV)"]
        A1["notebooks/EDA.ipynb: thống kê mô tả, IQR, tương quan"]
        A2["src/ml/modeling.ipynb: RobustScaler + KMeans (K=3) + PCA 2D"]
        A3["demo/app.py: Streamlit train trực tiếp & dự đoán cụm"]
        A4["data visualization.pbix: Power BI (TODO: xác nhận nguồn DB/CSV)"]
    end
```

---

## 3. Các giai đoạn chính & Vai trò từng module

| Giai đoạn / Nhóm | File / Module | Vai trò & Hàm chính |
|---|---|---|
| **Orchestrator** | [main.py](main.py) | Điều phối tuần tự 3 bước `CRAWL -> CLEAN -> LOAD` cho ngày `today + DAYSOFF` (`DAYSOFF = 2`), đọc `routes.json` và `src/database/config.json`, nghỉ `8s` giữa mỗi tuyến. |
| **Extract** | [crawling.py](src/extract/crawling.py) | `crawl_vexere(start_city, dest_city, days=0)` khởi tạo Chrome (`headless=False`), mở Vexere, áp bộ lọc, click tải thêm chuyến (`max_click=6`), thu thập dữ liệu và gọi `driver.quit()`. |
| **Extract** | [trip_actions.py](src/extract/trip_actions.py) | `set_search_filters`, `click_search_button`, `show_more_trips`, `crawl_and_parse_each_trip` (mở `.ant-btn.bus-rating-button`, đợi `.overall-rating`, trích tối đa `60,000` ký tự `outerHTML` + `page_source`). |
| **Extract** | [trip_parser.py](src/extract/trip_parser.py) | `parse_trip_from_container_and_rating_tab` tổng hợp `parse_filter_info`, `compile_trip_info` (`parse_trip_info`, `parse_trip_timing`, `parse_fare_element`) và `parse_trip_rating_from_rating_tab`. |
| **Transform** | [cleaning.py](src/transform/cleaning/cleaning.py) | `clean_vexere(df)` điều phối làm sạch, gọi `filter_logic`, `remove_useless_cols` (bỏ 5 cột thừa), `dropna()` và `drop_duplicates()`. |
| **Transform** | [schedule_price_cleaner.py](src/transform/cleaning/schedule_price_cleaner.py) | `normalize_fare_values`, `normalize_time_format`, `normalize_date_format` (`T4, 12/11/2025` -> `2025-11-12`), `convert_duration_to_minutes` (`11h` -> `660`). |
| **Transform** | [rating_cleaner.py](src/transform/cleaning/rating_cleaner.py) | `extract_overall_and_num_reviews` (tách `4.7 (3485)`), `rename_rating_title` (7 cột tiếng Việt -> `rating_*`), `fill_na_rating_cols` (điền `median`). |
| **Transform** | [bus_info_cleaner.py](src/transform/cleaning/bus_info_cleaner.py) | `extract_number_of_seats` (trích số ghế từ `seat_type`), `clean_bus_company_name` (bỏ hậu tố trong ngoặc `(...)`). |
| **Transform** | [location_cleaner.py](src/transform/cleaning/location_cleaner.py) | `normalize_location_type` chuẩn hóa điểm đón/trả về 3 nhóm: `Bến xe`, `Văn phòng`, `Other`. |
| **Load & DB** | [loading.py](src/load/loading.py) | `insert_trips_from_dataframe(db, df)` duyệt từng dòng để upsert nhà xe/thành phố/tuyến, chèn `company_route_ratings` và `trips`. |
| **Load & DB** | [db_manager.py](src/database/db_manager.py) | Class `DatabaseManager` bọc `psycopg2` (context manager `__enter__`/`__exit__`, `execute`, `fetch_one`, `execute_returning_id`, `get_or_insert_*`, `insert_*`). |
| **Load & DB** | [schema.sql](src/sql/schema.sql) | DDL PostgreSQL định nghĩa 5 bảng quan hệ, khóa ngoại và các ràng buộc `CHECK`/`UNIQUE`. |
| **Utils** | [selenium_utils.py](src/utils/selenium_utils.py) | `create_driver` (ChromeOptions tắt ảnh/CSS/font/notifications + `ChromeDriverManager().install()`), `wait_for_clickable`, `wait_for_invisible`, `wait_for_present`, `click_button`. |
| **Utils** | [file_utils.py](src/utils/file_utils.py) | `load_routes` (được `main.py` sử dụng). Các hàm `to_csv`, `read_csv`, `save_df`, `read_df`, `list_files` hiện chưa được gọi trong pipeline. |
| **Utils** | [log_utils.py](src/utils/log_utils.py) | `log(msg)` (in `[HH:MM:SS] ...` ra stdout) và `log_exception(e)` (in file và số dòng xảy ra lỗi). |
| **Analytics / ML / Demo** | [EDA.ipynb](notebooks/EDA.ipynb) · [modeling.ipynb](src/ml/modeling.ipynb) · [app.py](demo/app.py) | Phân tích EDA (28,656 dòng); thử nghiệm K=2..8, huấn luyện `KMeans(K=3)` + `PCA(2D)`; app Streamlit cho phép nhập thông số chuyến xe để dự đoán và giải thích cụm. |

---

## 4. Nguồn dữ liệu đầu vào & Định dạng dữ liệu đầu ra

### Đầu vào
- **`routes.json`**: Cấu hình 3 điểm xuất phát × 8 điểm đến = **24 tuyến 1 chiều**:
  - `Sài Gòn` -> Gia Lai, Bình Thuận, Ninh Thuận, Đắk Lắk, Phú Yên, Nha Trang, Bà Rịa-Vũng Tàu, Đà Lạt.
  - `Hà Nội` -> Hà Giang, Quảng Ninh, Thanh Hóa, SaPa, Ninh Bình, Hải Phòng, Nghệ An, Sơn La.
  - `Đà Nẵng` -> Quảng Nam, Quảng Ngãi, Huế, Hà Nội, Sài Gòn, Quảng Ninh, Ninh Bình, Nha Trang.
- **`data/site/vexere_trips_raw_sample.html`** (~1.25 MB): Bản lưu HTML DOM mẫu của trang kết quả Vexere chứa các selector thực tế (`bus-name`, `bus-rating`, `seat-type`, `from-to-content`, `fare`, `fareSmall`, `fare-sale`, `detail-rating`, `overall-rating`, `load-more`).

### Raw CSV (`data/raw/YYYY_MM_DD_raw.csv`) — 22 cột
- **Các cột (22)**: `company_name`, `bus_rating`, `seat_type`, `departure_time`, `pickup_point`, `arrival_date`, `arrival_time`, `dropoff_point`, `duration`, `price_original`, `price_discounted`, `percent_discount`, `departure_date`, `start_point`, `destination`, `An toàn`, `Thông tin chính xác`, `Thông tin đầy đủ`, `Thái độ nhân viên`, `Tiện nghi & thoải mái`, `Chất lượng dịch vụ`, `Đúng giờ`.
- **Ví dụ thô**: `bus_rating='4.7 (3485)'`, `seat_type='Limousine 34 Giường VIP'`, `duration='11h'`, `price_original='350.000đ'`, `price_discounted='300.000đ'`, `departure_date='T4, 12/11/2025'`.

### Processed CSV (`data/processed/YYYY_MM_DD_cleaned.csv`) — 21 cột
- **Các cột (21)**: `company_name`, `departure_time`, `pickup_point`, `arrival_time`, `dropoff_point`, `price_original`, `price_discounted`, `departure_date`, `start_point`, `destination`, `rating_safety`, `rating_info_accuracy`, `rating_info_completeness`, `rating_staff_attitude`, `rating_comfort`, `rating_service_quality`, `rating_punctuality`, `rating_overall`, `reviewer_count`, `number_of_seat`, `duration_minutes`.
- **Biến đổi chính**: Chuẩn hóa giá vé thành số nguyên VNĐ (nếu `price_discounted == 0` thì gán bằng `price_original`), tách `rating_overall` và `reviewer_count`, trích `number_of_seat`, quy đổi `duration_minutes`, chuẩn hóa ngày `YYYY-MM-DD`, bỏ 5 cột thừa (`bus_rating`, `seat_type`, `arrival_date`, `duration`, `percent_discount`).

### PostgreSQL Schema (`src/sql/schema.sql`) — 5 bảng

| Bảng | Khóa & Ràng buộc chính | Các cột chính |
|---|---|---|
| `bus_companies` | `company_id SERIAL PK`, `UNIQUE(company_name)` | `company_name VARCHAR(100)` |
| `cities` | `city_id SERIAL PK`, `UNIQUE(city_name)` | `city_name VARCHAR(50)` |
| `routes` | `route_id SERIAL PK`, `UNIQUE(start_city_id, destination_city_id)`, `CHECK(start_city_id <> destination_city_id)` | `start_city_id INT FK`, `destination_city_id INT FK` |
| `trips` | `trip_id SERIAL PK`, `FK(company_id, route_id)`, `CHECK(number_of_seat > 0)`, `CHECK(duration_minutes > 0)`, `CHECK(price >= 0)` | `departure_date`, `departure_time`, `arrival_time`, `duration_minutes`, `pickup_point`, `dropoff_point`, `price_original`, `price_discounted`, `number_of_seat` |
| `company_route_ratings` | `id SERIAL PK`, `FK(company_id, route_id)`, `UNIQUE(company_id, route_id, crawl_date)` | `crawl_date DATE`, `reviewer_count INT`, `rating_overall`, `rating_safety`, `rating_info_accuracy`, `rating_info_completeness`, `rating_staff_attitude`, `rating_comfort`, `rating_service_quality`, `rating_punctuality` (`NUMERIC(3,2)`) |

> **Lưu ý tài liệu**: Ảnh sơ đồ tham khảo tại `assets/readme_img/image.png` có một số điểm khác nhẹ so với `src/sql/schema.sql` (thiếu cột `arrival_time` ở `trips`, ghi sai chính tả `craw_date`, `rating_service_quanlity`, kiểu `id VARCHAR(100)`). File [schema.sql](src/sql/schema.sql) là đặc tả chính xác đang chạy thực tế.

### Đầu ra ML / BI / Streamlit
- **Streamlit (`demo/app.py`)**: Hiển thị bảng dữ liệu train sau feature engineering, biểu đồ scatter `PCA 2D`, bảng kết quả dự đoán cụm (`predicted_cluster` `0`/`1`/`2`) và phần diễn giải trực quan cho chuyến xe mới. Hiện chưa xuất file model `.pkl`/`.joblib`.
- **Power BI (`data visualization.pbix`, 574 KB)**: Dashboard trực quan hóa phân tích chuyến xe. (`TODO:` Xác nhận nguồn kết nối dữ liệu của file `.pbix` và tóm tắt các trang báo cáo).

---

## 5. Tech Stack

| Nhóm | Công nghệ | Phiên bản / Ghi chú | Trạng thái trong `requirements.txt` |
|---|---|---|---|
| **Ngôn ngữ** | Python | `3.10+` (dùng type union `float \| int` và dict merge `\|`) | N/A |
| **Thu thập dữ liệu** | Selenium | Tự động hóa Chrome, click `Load More` & modal rating | **Thiếu** (cần cài thêm) |
| | `webdriver-manager` | Tự động tải ChromeDriver theo Chrome đang cài | **Thiếu** (cần cài thêm) |
| | BeautifulSoup4 (`bs4`) | `4.12.3` — parse HTML DOM | Có |
| **Xử lý dữ liệu** | Pandas | `2.1.4` — ETL & feature engineering | Có |
| | NumPy | `1.26.4` — tính toán vector, `log1p`, `sqrt` | Có |
| **Machine Learning** | scikit-learn | `1.3.2` — `RobustScaler`, `KMeans`, `PCA`, `silhouette_score` | Có |
| | SciPy / Joblib | `1.11.4` / `1.3.2` (có trong `requirements.txt`, chưa import trực tiếp) | Có |
| **Cơ sở dữ liệu** | PostgreSQL | Lưu trữ 5 bảng chuẩn hóa (`src/sql/schema.sql`) | N/A |
| | `psycopg2` / `psycopg2-binary` | Kết nối Python <-> PostgreSQL | **Thiếu** (cần cài thêm) |
| **Trực quan hóa & Demo** | Streamlit | Giao diện web dự đoán phân khúc chuyến xe | **Thiếu** (cần cài thêm) |
| | Matplotlib | Vẽ biểu đồ phân phối, Elbow, PCA 2D | **Thiếu** (cần cài thêm) |
| | Seaborn | Vẽ biểu đồ trong `src/ml/modeling.ipynb` | **Thiếu** (cần cài thêm) |
| | Power BI / Jupyter | `data visualization.pbix` và `EDA.ipynb`, `modeling.ipynb` | N/A |

---

## 6. Cấu trúc thư mục

```text
ds-vexere-analysis/
├── .gitattributes
├── .gitignore
├── README.md
├── data visualization.pbix
├── main.py
├── requirements.txt
├── routes.json
├── assets/
│   └── readme_img/
│       ├── image.png
│       └── pipeline_project.jpg
├── data/
│   ├── processed/
│   │   └── 2025_11_12_cleaned.csv ... 2025_11_23_cleaned.csv (12 files)
│   ├── raw/
│   │   └── 2025_11_12_raw.csv ... 2025_11_23_raw.csv (12 files)
│   └── site/
│       └── vexere_trips_raw_sample.html
├── demo/
│   └── app.py
├── docs/
│   ├── Report - Ứng dụng học máy trong phân cụm các chuyến xe khách theo mức giá và mức độ hài lòng - Nhóm 9.pdf
│   └── Slide - Ứng dụng học máy trong phân cụm các chuyến xe khách theo mức giá và mức độ hài lòng - Nhóm 9.pdf
├── notebooks/
│   └── EDA.ipynb
└── src/
    ├── database/
    │   ├── __init__.py
    │   ├── config.json
    │   └── db_manager.py
    ├── extract/
    │   ├── crawling.py
    │   ├── trip_actions.py
    │   └── trip_parser.py
    ├── load/
    │   └── loading.py
    ├── ml/
    │   └── modeling.ipynb
    ├── sql/
    │   └── schema.sql
    ├── transform/
    │   └── cleaning/
    │       ├── bus_info_cleaner.py
    │       ├── cleaning.py
    │       ├── location_cleaner.py
    │       ├── rating_cleaner.py
    │       └── schedule_price_cleaner.py
    └── utils/
        ├── file_utils.py
        ├── log_utils.py
        └── selenium_utils.py
```

---

## 7. Cách chạy pipeline

### Điều kiện tiên quyết & Chuẩn bị môi trường
- **Python**: `3.10+`
- **Google Chrome**: Cần cài sẵn trên máy (ChromeDriver được `webdriver-manager` tự tải khi chạy).
- **PostgreSQL**: Đang hoạt động tại local (`localhost:5432`).
- **Thư viện Python**: Do `requirements.txt` hiện thiếu 6 thư viện runtime, chạy đủ cả 2 lệnh sau trong môi trường ảo:

```bash
pip install -r requirements.txt
pip install selenium webdriver-manager psycopg2-binary streamlit matplotlib seaborn
```

### Khởi tạo PostgreSQL Schema

```bash
psql -U postgres -c "CREATE DATABASE vexere_db;"
psql -U postgres -d vexere_db -f src/sql/schema.sql
```

### Chạy toàn bộ pipeline ETL

```bash
python main.py
```

- **Lưu ý thực thi**:
  - `main.py` chạy **tuần tự cả 3 bước** (`CRAWL` -> `CLEAN` -> `LOAD`) và **hiện chưa hỗ trợ CLI flags** (như `--skip-crawl` hay `--only-load`). Nếu cần chạy riêng lẻ từng giai đoạn, có thể import trực tiếp trong Python (`crawl_vexere`, `clean_vexere`, hoặc `insert_trips_from_dataframe`).
  - `src/extract/crawling.py` hardcode `headless=False`, nên khi chạy sẽ mở cửa sổ Chrome có giao diện (cần môi trường có display/GUI).
  - `main.py` chỉ truyền `DATABASE`, `USER`, `PASSWORD` vào `DatabaseManager`, không truyền `HOST` và `PORT`, nên kết nối DB luôn fallback về mặc định `localhost:5432` dù chỉnh sửa `HOST`/`PORT` trong `config.json`.
  - `TODO:` Xác nhận lại bộ selector của Vexere.com khi chạy crawl trực tiếp (chưa chạy live crawl kiểm chứng lại DOM mới nhất).

### Chạy Streamlit Demo & Mở Notebooks

```bash
# Bắt buộc chạy từ thư mục gốc repository vì demo/app.py dùng relative path "data/processed"
streamlit run demo/app.py
```

```bash
# Mở notebook phân tích và huấn luyện mô hình
jupyter notebook notebooks/EDA.ipynb src/ml/modeling.ipynb
```

---

## 8. Cấu hình

- **Biến môi trường**: Hiện codebase **chưa sử dụng `.env` hay biến môi trường** (`os.getenv` / `os.environ`).
- **Cấu hình CSDL (`src/database/config.json`)**:

```json
{
  "DB_CONNECTION": {
    "USER": "<USER>",
    "HOST": "localhost",
    "DATABASE": "vexere_db",
    "PASSWORD": "<PASSWORD>",
    "PORT": 5432
  }
}
```

> ⚠️ **Lưu ý bảo mật**: Không commit thông tin mật khẩu thật lên repository công khai; cân nhắc tách `config.json` khỏi Git tracking và bổ sung `.gitignore`.

- **Cấu hình tuyến đường (`routes.json`)**: Khai báo danh sách object `{ "from_city": "...", "to_cities": [...] }` gồm 3 hub × 8 điểm đến = 24 tuyến.
- **Tham số chính trong mã nguồn**:
  - **Crawl (`main.py`, `crawling.py`, `trip_actions.py`, `selenium_utils.py`)**: `DAYSOFF = 2` (crawl chuyến khởi hành sau 2 ngày), `time.sleep(8)` giữa mỗi tuyến, `headless = False`, `max_click = 6` khi tải thêm chuyến, `set_page_load_timeout(30)`, `implicitly_wait(5)`, giới hạn trích xuất `outerHTML[:60000]`.
  - **ML Clustering (`src/ml/modeling.ipynb`, `demo/app.py`)**:
    - 5 features đầu vào: `wilson_score` (`z = 1.96`), `log_price` (`log1p(real_price)`), `fairness_index` (`wilson_score / sqrt(real_price)`), `trust_score`, `service_score`.
    - Scaling & Model: `RobustScaler()` -> `KMeans(n_clusters=3, n_init=10)` -> `PCA(n_components=2)`.
    - **Khác biệt seed cần lưu ý**: `src/ml/modeling.ipynb` dùng `random_state=42`, còn `demo/app.py` dùng `random_state=40`. (`TODO:` Kiểm tra và đồng bộ thứ tự nhãn cụm `0/1/2` giữa `app.py` và `modeling.ipynb` để đảm bảo `cluster_meanings` khớp đúng centroid).

---

## 9. Xử lý lỗi, Logging & Tính Idempotent

- **Xử lý lỗi (Error Isolation)**:
  - **Tầng Extract (`trip_actions.py`, `trip_parser.py`)**: Bắt `TimeoutException`, `WebDriverException`, `Exception` trên từng chuyến/lần click để bỏ qua chuyến lỗi và tiếp tục tuyến; `parse_filter_info` có `try/except` trả `None`. Tuy nhiên `driver.quit()` chưa nằm trong `try...finally`.
  - **Tầng Load (`db_manager.py`, `loading.py`)**: Bắt lỗi theo từng truy vấn và từng dòng DataFrame, gọi `self.conn.rollback()` khi `execute`/`execute_returning_id` lỗi và tiếp tục các dòng sau.
  - **Tầng Pipeline (`main.py`, `cleaning.py`)**: Không có `try/except` tổng ở cấp pipeline; nếu cấu trúc HTML hoặc định dạng cột đầu vào thay đổi bất ngờ, pipeline sẽ dừng.
- **Logging & Retry**:
  - Dùng `src/utils/log_utils.py` (`log` in `[HH:MM:SS] ...`, `log_exception` in file + dòng lỗi) xen kẽ `print()` ra stdout; chưa sử dụng module `logging` chuẩn hay ghi ra file log.
  - **Không có cơ chế auto-retry / backoff** (chỉ dùng `WebDriverWait` chờ element xuất hiện).
- **Tính Idempotent khi chạy lại**:
  - **Raw & Processed CSV**: Idempotent theo ngày (`YYYY_MM_DD_raw.csv`, `YYYY_MM_DD_cleaned.csv` ghi đè khi chạy lại cùng ngày mục tiêu).
  - **Bảng `cities`, `routes`, `bus_companies`**: Idempotent qua cơ chế `get_or_insert_*`.
  - **Bảng `company_route_ratings`**: Idempotent theo `(company_id, route_id, crawl_date)` nhờ `ON CONFLICT (company_id, route_id, crawl_date) DO NOTHING` (lưu ý `loading.py` dùng `date.today()` làm `crawl_date`).
  - **Bảng `trips`**: **Chưa idempotent** — chưa có natural unique key hay `ON CONFLICT`, nên chạy lại `main.py` trong cùng ngày sẽ chèn trùng bản ghi chuyến xe vào bảng `trips`.

---

## 10. Kết quả & Benchmark

### Quy mô tập dữ liệu đã thu thập (12 ngày: 12/11/2025 – 23/11/2025)

| Chỉ số | Giá trị xác minh | Ghi chú |
|---|---|---|
| Dữ liệu thô (`data/raw/`) | **29,507 dòng** (12 file CSV) | Từ 582 dòng (~127 KB) ngày 12/11 đến 2,656–2,887 dòng/ngày (~585–636 KB) ở 10 ngày cuối |
| Dữ liệu sạch (`data/processed/`) | **28,656 dòng × 21 cột** (12 file CSV) | Đã loại 851 dòng ở bước transform |
| Nhà xe & khung giờ duy nhất | **344** nhà xe · **405** giờ khởi hành | Theo `notebooks/EDA.ipynb` |
| Missing values & trùng dòng hoàn toàn | **0** missing · **0** duplicate rows | Sau bước clean |

### Thống kê EDA (`notebooks/EDA.ipynb` trên 28,656 dòng)
- **`price_original`**: mean **332,553 VNĐ**, std **158,361 VNĐ**, min **0**, max **1,200,000 VNĐ**; outliers IQR **1,405 dòng (4.90%)** ở ngưỡng trên 682,500 VNĐ. *(Lưu ý: còn **365 dòng (1.27%)** có `price_original == 0` lọt qua `filter_logic()` do dùng toán tử `|`, và được lọc bổ sung ở bước ML).*
- **`price_discounted`**: mean **308,612 VNĐ**, std **148,014 VNĐ**.
- **`rating_overall`**: mean **4.43 / 5.0** (min 0.00, max 5.00), outliers IQR **1,289 dòng (4.50%)**.
- **`number_of_seat`**: mean **22 ghế** (min 4, max 242).
- **Tương quan Pearson**: `price_original` ↔ `price_discounted` = **0.9601**; `price_original` ↔ `rating_overall` = **-0.2142**; `number_of_seat` ↔ `price_original` = **0.2022**.

### Kết quả mô hình phân cụm (`src/ml/modeling.ipynb`)
- **Kích thước tập huấn luyện**: Sau khi lọc `price_original != 0` còn **28,291 dòng**; sau `drop_duplicates()` trên 5 feature còn **2,600 mẫu duy nhất**.
- **Đánh giá K = 2..8 (`random_state=40`)**: Silhouette Score đạt **0.4677** (`K=2`), **0.3215** (`K=3`), **0.3278** (`K=4`), **0.3294** (`K=5`), **0.3071** (`K=6`), **0.3221** (`K=7`), **0.3234** (`K=8`). Nhóm chọn **K=3** theo biểu đồ Elbow (Inertia giảm mạnh từ >6,000 tại `K=1` xuống ~3,500 tại `K=2` và ~2,800 tại `K=3` rồi thoải dần) để phục vụ bài toán nghiệp vụ 3 phân khúc.
- **Mô hình cuối (`KMeans(n_clusters=3, random_state=42, n_init=10)`)**:
  - Silhouette Score: **0.3181**
  - Phương sai giữ lại qua PCA 2D: **88.09%**

| Cụm | Nhãn phân khúc | Số mẫu (trên 2,600 unique) | `wilson_score` | `log_price` | `trust_score` | `service_score` |
|---|---|---|---|---|---|---|
| **0** | Ngon - Bổ - Rẻ | **737** | 0.86 | 12.15 | 4.62 | 4.52 |
| **1** | Giá ảo - Chất lượng thấp | **582** | 0.59 | 12.95 | 3.98 | 3.77 |
| **2** | Cao cấp - Đáng tiền | **1,281** | 0.87 | 12.81 | 4.64 | 4.53 |

### Benchmark chưa đo lường
- `TODO:` Đo thời gian thực thi trung bình khi crawl đầy đủ 24 tuyến và ghi nhận cấu hình phần cứng chạy thực tế.
- `TODO:` Xác nhận nguồn dữ liệu kết nối của `data visualization.pbix` (PostgreSQL hay CSV) và tổng hợp các biểu đồ/trang chính trong báo cáo Power BI.

---

## 11. Hướng phát triển tiếp theo

1. **Chuẩn hóa môi trường & bảo mật**: Bổ sung 6 package còn thiếu vào `requirements.txt`, tách thông tin kết nối DB sang `.env` + `.env.example`, gỡ `src/database/config.json` và các file `.pyc` khỏi Git index, và truyền đủ `HOST`/`PORT` vào `DatabaseManager` trong `main.py`.
2. **Sửa lỗi dữ liệu & tăng độ bền ETL**: Sửa điều kiện `filter_logic()` trong `cleaning.py` (`|` -> `&`) để chặn 365 dòng giá vé `0`, kiểm tra `NaN` trước các phép `.str` trong `cleaner`, bọc `driver.quit()` trong `try...finally`, và xử lý an toàn trường hợp chuyến xe chưa có rating trong `trip_parser.py`.
3. **Đảm bảo Idempotency & tối ưu Database**: Thêm natural unique constraint + `ON CONFLICT` cho bảng `trips`, lưu tường minh `crawl_date` từ metadata, thay `df.iterrows()` bằng batch insert (`execute_values`), và bổ sung index trên `(route_id, departure_date)`.
4. **Cải tiến Crawler & CLI**: Bổ sung `argparse` cho `main.py` (`--stage`, `--headless`, `--daysoff`), thêm cơ chế retry/backoff khi request thất bại, và tối ưu tái sử dụng browser session hoặc chuyển sang Playwright/API nếu khả dụng.
5. **Productionize ML & Kiểm thử**: Lưu artifact `(RobustScaler, KMeans, centroid_label_map)` bằng `joblib`, áp dụng `@st.cache_resource` và kết nối `demo/app.py` với PostgreSQL; bổ sung `LICENSE`, unit tests (`pytest` dựa trên `data/site/vexere_trips_raw_sample.html`) và data quality checks trước khi nạp DB.

---

## Tài liệu tham khảo & Tác giả

- Báo cáo học thuật: [Report - Nhóm 9.pdf](docs/Report%20-%20%E1%BB%A8ng%20d%E1%BB%A5ng%20h%E1%BB%8Dc%20m%C3%A1y%20trong%20ph%C3%A2n%20c%E1%BB%A5m%20c%C3%A1c%20chuy%E1%BA%BFn%20xe%20kh%C3%A1ch%20theo%20m%E1%BB%A9c%20gi%C3%A1%20v%C3%A0%20m%E1%BB%A9c%20%C4%91%E1%BB%99%20h%C3%A0i%20l%C3%B2ng%20-%20Nh%C3%B3m%209.pdf)
- Slide thuyết trình: [Slide - Nhóm 9.pdf](docs/Slide%20-%20%E1%BB%A8ng%20d%E1%BB%A5ng%20h%E1%BB%8Dc%20m%C3%A1y%20trong%20ph%C3%A2n%20c%E1%BB%A5m%20c%C3%A1c%20chuy%E1%BA%BFn%20xe%20kh%C3%A1ch%20theo%20m%E1%BB%A9c%20gi%C3%A1%20v%C3%A0%20m%E1%BB%A9c%20%C4%91%E1%BB%99%20h%C3%A0i%20l%C3%B2ng%20-%20Nh%C3%B3m%209.pdf)
- **Tác giả**: An Le — [GitHub @Le-AnV](https://github.com/Le-AnV) · [LinkedIn](https://www.linkedin.com/in/van-an-le-87b267371/)
