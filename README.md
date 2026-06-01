# 📊 COVID-19 Global Data Insights & Analytics (ASM2)

Dự án sử dụng ngôn ngữ **Python** để xử lý, trực quan hóa và phân tích chuyên sâu dữ liệu dịch tễ học của đại dịch **COVID-19** trên phạm vi toàn cầu cũng như chi tiết tại Việt Nam. Dữ liệu được tổng hợp từ nguồn uy tín của Đại học *Johns Hopkins CSSE* từ giai đoạn bùng phát đầu năm 2020 đến tháng 8/2021.

---

## 📌 Các Tính Năng Chính Trong Bài Phân Tích
* **Xử lý & Làm sạch dữ liệu:** Chuẩn hóa dữ liệu chuỗi thời gian (Time-series) về số ca nhiễm, tử vong và phục hồi.
* **Tổng quan Toàn cầu (Global Analytics):** Thống kê các quốc gia chịu ảnh hưởng nặng nề nhất, biểu diễn bản đồ nhiệt (Heatmap) tương tác bằng `Folium`.
* **Phân tích theo Lục địa & Quốc gia:** Đánh giá tốc độ lây lan, tỷ lệ tử vong/phục hồi giữa các khu vực địa lý, tập trung phân tích sâu làn sóng dịch tại Việt Nam.
* **Trực quan hóa nâng cao:** Sử dụng đồ thị tương tác sinh động (`Plotly`, `Seaborn`, `Matplotlib`) để theo dõi biểu đồ đường cong dịch bệnh.
* **Phân tích nâng cao:** Ứng dụng các kỹ thuật phân tích xu hướng để đưa ra các dự đoán, đánh giá về đỉnh dịch.

---

## 🛠️ Yêu Cầu Hệ Thống & Cài Đặt

### 1. Yêu cầu cài đặt Python
Đảm bảo máy tính của bạn đã cài đặt **Python 3.8+** và một môi trường chạy Notebook (như **Jupyter Notebook**, **JupyterLab** hoặc **VS Code**).

### 2. Cài đặt các thư viện cần thiết
Mở Terminal / Command Prompt và chạy lệnh sau để cài đặt toàn bộ thư viện phục vụ cho dự án:

```bash
pip install pandas numpy matplotlib seaborn plotly folium notebook
