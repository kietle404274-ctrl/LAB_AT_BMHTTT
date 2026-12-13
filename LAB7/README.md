# LAB 7 - Xây dựng chính sách Web Protection trên pfSense + Web Proxy

## 1. Thông tin sinh viên
- **Họ và tên:** Lê Vũ Kiệt
- **MSSV:** 1150080100
- **Lớp:** 11_ĐH_CNPM2
- **Học phần:** An toàn và Bảo mật Hệ thống Thông tin
- **Video demo YouTube:** https://youtu.be/5b4pk-6L75s

## 2. Nội dung đã thực hiện
- Dựng máy ảo WEB-PROXY (Ubuntu 24.04 LTS, 10.6.0.30) chạy chuỗi E2Guardian (:8080) → Squid (:3128) kết hợp ClamAV.
- Khởi tạo 13 website mô phỏng `*.lab7.test` trên DMZ-WEB (172.16.6.10) và cấu hình DNS zone trên DC01.
- Cấu hình Alias và Firewall ruleset trên pfSense ép lưu lượng Web qua proxy và chặn direct TCP 80/443 chống bypass.
- Kiểm thử chính sách lọc web, quét virus EICAR bằng ClamAV và trả lời 10 câu hỏi phân tích.

## 3. Kết quả thực hiện
- Hoàn thành kiến trúc pfSense + Web Proxy chuyên dụng, kiểm thử chống bypass và trả lời đủ 10 câu hỏi.

## 4. Tệp báo cáo trong thư mục
- `06_LAB7_WebProtection_PfSense_Proxy_1150080100_LeVuKiet.docx`
