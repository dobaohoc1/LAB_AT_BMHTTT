# BÁO CÁO THỰC HÀNH LAB 12
- **Họ và tên:** Đỗ Bảo Học
- **Mã số sinh viên:** 1150080135
- **Tên bài Lab:** LAB 12 – Mã hóa khóa công khai (tương ứng nội dung Lab 3)
- **Link Video thực hành (YouTube):** [https://www.youtube.com/@baohoc6710]

## 1. Nội dung đã thực hiện
Bài 3.1 – RSA (Console – RSADemo.java): Tạo cặp khóa RSA 2048 và 3072 bit, mã hóa/giải mã chuỗi HELLO RSA bằng đệm OAEPWithSHA-256AndMGF1Padding, đo thời gian tạo khóa và kiểm chứng giới hạn bản rõ (
Bài 3.2 – RSA (Swing – frm_RSA): Giao diện chọn kích thước khóa, tạo khóa, mã hóa/giải mã và quan sát tính ngẫu nhiên của đệm OAEP (cùng bản rõ cho ra các bản mã khác nhau ở mỗi lần mã hóa).
Bài 3.3 – ECC / ECIES (frm_ECC): Dùng đường cong secp256r1 (P-256), sinh cặp khóa tạm (ephemeral), tính bí mật chung ECDH, dẫn xuất khóa qua HKDF-SHA256 và mã hóa bằng AES-256-GCM. Hỗ trợ Save Keys / Load Keys (tệp khóa thử nghiệm) và phát hiện giải mã sai khóa (AEADBadTagException: Tag mismatch).
Bài 3.4 – Hệ mã lai RSA + AES-GCM (frm_RSA_AES): Mã hóa văn bản dài trên 
1.000 ký tự bằng khóa phiên AES-256 ngẫu nhiên và dùng RSA-2048 bọc khóa AES. Tích hợp nút Sửa 1 ký tự bản mã để kiểm chứng khả năng phát hiện sai lệch toàn vẹn của AES-GCM.
Bài 3.5 – Chữ ký số ECDSA (frm_ECC_Signature): Ký thông điệp THONG DIEP A bằng khóa riêng và xác minh bằng khóa công khai (VALID màu xanh); phát hiện sửa thông điệp thành THONG DIEP B hoặc sai khóa công khai (INVALID màu đỏ).
Tích hợp SQL Server (frm_KetNoiSQL, frm_LichSu): Kết nối tới LAB3_MaHoaKhoaCongKhai bằng tài khoản đặc quyền tối thiểu lab3_user, tự động ghi nhận lịch sử thành công/thất bại vào bảng dbo.History và đối chiếu thống kê trên SSMS.

## 2. Kết quả thực hiện
Hoàn thành
## 3. Các lưu ý
Toàn bộ chi tiết phân tích 6 câu hỏi lý thuyết của Mục D và đầy đủ các hình ảnh minh chứng bắt buộc được trình bày chi tiết trong file báo cáo Word đính kèm trong thư mục này.
