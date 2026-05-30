# Nhận xét Khoa học và Cấu trúc Tiền xử lý

Dựa vào mã nguồn trong `src/create_visualizations.py` và tài liệu `README.md`, dưới đây là giải thích về cấu trúc tiền xử lý dữ liệu và các nhận xét khoa học được đúc rút cho 4 biểu đồ trong thư mục `output`:

### 1. Bản đồ nhiệt thời tiết (`weather_heatmap.png`)
**Cấu trúc tiền xử lý:**
- Dữ liệu đầu vào từ `weather_data.csv` được nhóm (groupby) theo hai biến là `city` (thành phố) và `month` (tháng).
- Tính giá trị trung bình (`mean`) của cột `avg_temp` (nhiệt độ trung bình).
- Sử dụng hàm `pivot` để xoay trục dữ liệu: chuyển các thành phố thành các hàng (index) và các tháng thành các cột (columns), sau đó sắp xếp lại các cột theo thứ tự tháng từ 1 đến 12 để tạo thành ma trận nhiệt độ.

**Nhận xét khoa học:**
- Biểu đồ cho thấy rõ sự phân hóa khí hậu và biên độ nhiệt dao động theo mùa giữa các vùng địa lý khác nhau. Trong khi các thành phố như Chicago và Bắc Kinh có sự biến động nhiệt độ mạnh mẽ giữa mùa hè và mùa đông (thể hiện rõ đặc trưng khí hậu ôn đới/lục địa), thì Mumbai duy trì nền nhiệt độ cao ổn định quanh năm (khí hậu nhiệt đới), và Auckland có nền nhiệt độ ôn hòa, ít biến động (khí hậu hải dương).

### 2. Biểu đồ phân tán thời tiết (`weather_scatter.png`)
**Cấu trúc tiền xử lý:**
- Cột `precip` (lượng mưa) chứa các giá trị không phải số (ví dụ ký tự `T` tượng trưng cho lượng mưa vết - trace). Tiền xử lý ép kiểu cột này sang dạng số (`pd.to_numeric` với `errors='coerce'`) và điền các giá trị lỗi/khuyết (NaN) bằng `0.0`.
- Tạo một dải kích thước (size_range) động từ 20 đến 300 để ánh xạ tương ứng với giá trị lượng mưa lớn hay nhỏ, giúp kích thước của điểm trên biểu đồ biểu diễn trực quan cường độ mưa.

**Nhận xét khoa học:**
- Có mối tương quan nhất định giữa nhiệt độ, độ ẩm và lượng mưa. Các hiện tượng mưa lớn (các điểm có kích thước lớn) thường tập trung ở những ngày có độ ẩm tương đối từ mức trung bình đến cao. Đồng thời, biểu đồ phân tách rõ các đặc trưng vi khí hậu của từng thành phố: Mumbai và Auckland thường có độ ẩm và lượng mưa cao hơn, trong khi những ngày lạnh ở Chicago hay Bắc Kinh lại có xu hướng rất khô hanh (độ ẩm thấp và hầu như không có mưa).

### 3. Bản đồ nhiệt dị thường nhiệt độ toàn cầu (`global_temp_heatmap.png`)
**Cấu trúc tiền xử lý:**
- Bỏ qua dòng tiêu đề đầu tiên (`skiprows=1`) của file `global_temp.csv` vì chứa siêu dữ liệu dư thừa.
- Thay thế các chuỗi `"***"` (đại diện cho dữ liệu bị thiếu) thành giá trị `pd.NA` và ép kiểu toàn bộ các cột tháng sang dạng số.
- Sử dụng kỹ thuật `melt` (chuyển dữ liệu từ dạng bảng rộng sang dạng dài) để tạo ra các cặp Năm - Tháng - Dị thường nhiệt độ. Sau đó chuyển đổi tên tháng (Jan, Feb...) thành số và dùng `pivot` để xoay ngược lại thành ma trận chuẩn (Năm x Tháng) để vẽ heatmap.

**Nhận xét khoa học:**
- Biểu đồ cung cấp bằng chứng trực quan và mạnh mẽ về xu hướng Trái Đất đang nóng lên toàn cầu (Global Warming). Giai đoạn từ cuối thế kỷ 19 đến những năm 1930 chủ yếu hiển thị màu xanh (nhiệt độ lạnh hơn mức cơ sở 1951-1980), giai đoạn giữa thế kỷ 20 khá trung tính, trong khi từ những năm 1980 đến nay (đặc biệt là thập niên 2010-2020) hoàn toàn bị bao phủ bởi màu đỏ sẫm (nhiệt độ tăng cao đột biến so với mức trung bình lịch sử).

### 4. Biểu đồ đường lượng mưa tại Minnesota (`minnesota_precip_line.png`)
**Cấu trúc tiền xử lý:**
- Kết hợp hai cột `year` (năm) và `mo` (tháng), thêm chuỗi `-01` (ngày 1 của tháng) rồi ép kiểu bằng `pd.to_datetime` để tạo ra một cột `date` chuẩn mực thời gian liên tục. 
- Sử dụng cột `date` mới này làm trục X để biểu diễn chuỗi thời gian liên tục thay vì các giá trị rời rạc.

**Nhận xét khoa học:**
- Chu kỳ thủy văn tại Minnesota tuân theo một quy luật mùa vụ rất chặt chẽ: lượng mưa ở tất cả các địa điểm khảo sát đều đạt đỉnh điểm vào các tháng mùa hè (tháng 6 đến tháng 8) và giảm mạnh vào mùa đông. Điều này phản ánh rõ nét tính chất của khí hậu lục địa. Đồng thời, biểu đồ cũng cho thấy có sự phân hóa lượng mưa về mặt không gian (ví dụ Waseca có xu hướng nhận lượng mưa nhỉnh hơn Morris).
