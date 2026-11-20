
# BÁO CÁO THỰC HÀNH LAB 11
- **Họ và tên:** Đỗ Bảo Học
- **Mã số sinh viên:** 1150080135
- **Tên bài Lab:** Lab 11 Mã hóa đối xứng hiện đại
- **Link Video thực hành (YouTube):** [https://www.youtube.com/@baohoc6710]

## 1. Nội dung đã thực hiện
2.1 DES Cipher: Mã hóa và giải mã với khóa 8 byte (DES/CBC/PKCS5Padding), IV ngẫu nhiên 8 byte, hỗ trợ lưu/mở tệp bản mã.
2.2 TripleDES (3DES) Cipher: Mã hóa và giải mã với khóa 24 byte (DESede/CBC/PKCS5Padding).
2.3 AES-256-GCM & Xác thực người dùng SQL Server:
Đăng ký (Register) và đăng nhập (Login) lưu salt (16 byte) và password_hash (PBKDF2-HMAC-SHA256, 120.000 vòng lặp) vào bảng dbo.app_users.
Cấp Ticket phiên làm việc sau khi đăng nhập thành công để sử dụng chức năng mã hóa/giải mã AES-GCM.
2.4 RC4 Cipher: Cài đặt thuật toán mã dòng RC4 (KSA + PRGA), xuất/nhập bản mã định dạng HEX.
2.5 Twofish Cipher: Sử dụng thư viện Bouncy Castle (TwofishEngine chế độ CBC), khóa dẫn xuất SHA-256, sinh IV ngẫu nhiên 16 byte (HEX) và lưu kèm IV vào tệp.
2.6 Bài tập nâng cao:
Bài 01 (Java Swing): AES-256-CTR với khóa 256-bit và Nonce 96-bit ngẫu nhiên.
Bài 02 (Python Tkinter): AES-256-CBC với đệm PKCS7, hỗ trợ chế độ tự kiểm thử --self-test và giao diện đồ họa.
Quản trị CSDL & Nhật ký: Kết nối động tới SQL Server và tự động ghi nhật ký thao tác vào bảng dbo.crypto_history.
  
## 2. Kết quả thực hiện
Hoàn thành
## 3. Các lưu ý
Toàn bộ chi tiết phân tích 6 câu hỏi lý thuyết của Mục D và đầy đủ các hình ảnh minh chứng bắt buộc được trình bày chi tiết trong file báo cáo Word đính kèm trong thư mục này.
