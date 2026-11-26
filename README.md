# Thiết kế dự án — Hồi quy ảnh X-quang ngực

## 1. Thiết kế tổng thể

Mô hình nhận một ảnh X-quang ngực và dự đoán một giá trị liên tục. Kiến trúc theo yêu cầu gồm:

```text
Ảnh X-quang → CNN → Global Average Pooling → Lớp tuyến tính → Giá trị dự đoán
```

Đầu ra là một số duy nhất, không dùng sigmoid hoặc softmax. Chọn trước một mục tiêu: tuổi hoặc kích thước khối u.

## 2. Quy trình xử lý dữ liệu

```text
Ảnh + bảng nhãn
      ↓
Kiểm tra ảnh, nhãn và mã bệnh nhân
      ↓
Chia tập huấn luyện / xác thực / kiểm thử
      ↓
Đọc ảnh, đổi kích thước và chuẩn hóa
      ↓
Tăng cường dữ liệu (chỉ áp dụng cho tập huấn luyện, nếu được chọn)
      ↓
Huấn luyện CNN hồi quy
      ↓
Đánh giá trên tập kiểm thử và lưu kết quả
```

### Kiểm tra và chia tập

- Tạo danh sách mẫu gồm đường dẫn ảnh, giá trị mục tiêu và mã bệnh nhân nếu có.
- Loại bỏ hoặc ghi nhận riêng ảnh không đọc được, nhãn thiếu, nhãn không hữu hạn và bản ghi trùng.
- Ưu tiên chia dữ liệu theo bệnh nhân để ảnh của một người không xuất hiện đồng thời ở tập huấn luyện và tập đánh giá.
- Cố định hạt giống ngẫu nhiên và lưu thông tin chia tập để có thể lặp lại thí nghiệm.
- Chỉ dùng tập kiểm thử ở bước đánh giá cuối cùng.

### Tiền xử lý ảnh

1. Đọc ảnh và chuyển về định dạng kênh mà mô hình sử dụng.
2. Đổi kích thước ảnh về kích thước cố định; ghi rõ cách xử lý tỷ lệ khung hình.
3. Chuẩn hóa cường độ điểm ảnh theo cùng một quy tắc.
4. Dùng quy trình tiền xử lý xác định cho tập xác thực và tập kiểm thử.
5. Chỉ áp dụng các phép biến đổi ngẫu nhiên trên tập huấn luyện.

Không bật lật ảnh ngang mặc định vì hướng và tính trái/phải có thể mang ý nghĩa y khoa. Chỉ dùng phép tăng cường phù hợp với ảnh X-quang và mục tiêu dự đoán.

### Xử lý giá trị mục tiêu

Lưu giá trị mục tiêu cùng đơn vị đo. Nếu chuẩn hóa nhãn để huấn luyện, chỉ tính trung bình và độ lệch chuẩn trên tập huấn luyện; chuyển dự đoán về đơn vị gốc trước khi tính chỉ số đánh giá.

## 3. Kiến trúc mô hình

- Dùng một mạng CNN làm bộ trích xuất đặc trưng ảnh.
- Áp dụng **Global Average Pooling** lên bản đồ đặc trưng.
- Dùng một lớp tuyến tính có một đầu ra để dự đoán giá trị liên tục.
- Giữ nguyên kiến trúc, cách khởi tạo và các thiết lập khác giữa những lần so sánh MAE/MSE.

## 4. Kế hoạch thí nghiệm

| Thí nghiệm | Hàm mất mát | Tăng cường dữ liệu | Mục đích |
|---|---|---|---|
| A | MAE | Tắt | Đường cơ sở với sai số tuyệt đối |
| B | MSE | Tắt | Đánh giá ảnh hưởng của hàm mất mát |
| C | MAE | Bật | Đánh giá tăng cường dữ liệu với MAE |
| D | MSE | Bật | Đánh giá tăng cường dữ liệu với MSE |

Dùng cùng cách chia dữ liệu, kiến trúc, quy tắc dừng và thiết lập huấn luyện trong các thí nghiệm. Chọn mô hình tốt nhất dựa trên tập xác thực, không dựa trên tập kiểm thử. Nếu tài nguyên hạn chế, thực hiện A và B trước, sau đó chạy C và D.

## 5. Đánh giá và kết quả cần lưu

Tính trên tập kiểm thử:

- **MAE:** sai số tuyệt đối trung bình, theo đơn vị của giá trị mục tiêu.
- **RMSE:** căn bậc hai của sai số bình phương trung bình, theo đơn vị của giá trị mục tiêu.
- Số ảnh và số bệnh nhân được đánh giá.
- Phân bố giá trị mục tiêu trong tập đánh giá.

Lưu các kết quả sau:

- Bảng so sánh các thí nghiệm A–D.
- Đường cong hàm mất mát của tập huấn luyện và xác thực.
- Biểu đồ giá trị thực tế so với giá trị dự đoán.
- Biểu đồ sai số dự đoán.
- Cấu hình, hạt giống ngẫu nhiên và thông tin chia tập của mỗi lần chạy.
- Trọng số mô hình tốt nhất theo kết quả trên tập xác thực.

## 6. Giới hạn

Kết quả phụ thuộc vào chất lượng ảnh, độ tin cậy của nhãn và cách chia dữ liệu. Đặc biệt, dự đoán kích thước khối u chỉ khả thi khi có số đo khối u tương ứng cho từng ảnh. Các chỉ số trong dự án chỉ phục vụ thực nghiệm học thuật, không chứng minh mô hình phù hợp cho chẩn đoán hoặc sử dụng lâm sàng.
# BC_course_work
