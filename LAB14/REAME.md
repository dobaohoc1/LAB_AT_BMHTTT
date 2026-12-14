# BÁO CÁO THỰC HÀNH LAB 14
- **Họ và tên:** Đỗ Bảo Học
- **Mã số sinh viên:** 1150080135
- **Tên bài Lab:** LAB 14 – Hàm băm, Chứng chỉ số X.509 và BCrypt (tương ứng nội dung Lab 5)
- **Link Video thực hành (YouTube):** [https://www.youtube.com/@baohoc6710]

## 1. Nội dung đã thực hiện
Bài 5.1 – Hàm băm MD5 (MD5Util, frm_MD5):
Băm văn bản UTF-8 ra chuỗi 32ký tự HEX; kiểm chứng trùng khớp vector chuẩn với "abc" (900150983cd24fb0d6963f7d28e17f72), chuỗi rỗng "" và hiệu ứng tuyết lở với "abd".
Bài 5.2 – Họ hàm băm SHA (SHAUtil, frm_SHA):Tính đồng thời SHA-1 (40 HEX), SHA-256 (64 HEX) và SHA-512 (128 HEX), hỗ trợ văn bản tiếng Việt có dấu UTF-8 và tự động lưu lịch sử vào SQL Server.
Bài 5.3 – Kiểm tra tính toàn vẹn tệp tin (FileHashUtil, frm_FileHash):Băm tệp hopdong.txt theo từng khối đệm 8 KB, xuất tệp sidecar hopdong.txt.sha256 đúng chuẩn sha256sum, xác minh trả về MATCH khi tệp nguyên vẹn và MISMATCH ngay lập tức khi sửa đổi 1 ký tự.
Bài 5.4 – Tạo chứng chỉ số X.509 tự ký (SSLUtil, frm_SSL):Sinh cặp khóa RSA 2048 bit, ký bằng SHA256withRSA (thời hạn 365 ngày) qua thư viện BouncyCastle, tự kiểm tra chữ ký và xuất tệp PEM (lab5_certificate.pem.txt → đổi sang .crt kiểm tra hợp lệ trên Windows Certificate Details / certutil -dump).
Bài 5.5 – Băm mật khẩu an toàn bằng BCrypt (BCryptUtil, UserDao, frm_BCrypt):Băm mật khẩu tối thiểu 8 ký tự với cost 12 (212 vòng lặp) và salt ngẫu nhiên 128 bit cho ra chuỗi 60 ký tự dạng $2a$12$....Hỗ trợ Hash Password, Verify Password (đúng/sai), Register SQL và Login SQL đối chiếu trực tiếp với bảng dbo.PasswordUsers.Tích hợp Microsoft SQL Server (DbConfig, HistoryDao, frm_KetNoiSQL, frm_LichSu):Kết nối cổng 14333 bằng tài khoản đặc quyền tối thiểu lab5_user (chỉ cấp SELECT, INSERT), sử dụng PreparedStatement chống SQL Injection và đối chiếu đầy đủ 3 bảng dữ liệu trên SSMS.

## 2. Kết quả thực hiện
Hoàn thành
## 3. Các lưu ý
Toàn bộ chi tiết phân tích 6 câu hỏi lý thuyết của Mục D và đầy đủ các hình ảnh minh chứng bắt buộc được trình bày chi tiết trong file báo cáo Word đính kèm trong thư mục này.
