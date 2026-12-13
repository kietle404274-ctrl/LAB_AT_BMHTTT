# LAB 8 - Local DNS Attack (DNS Spoofing và Cache Poisoning)

## 1. Thông tin sinh viên
- **Họ và tên:** Lê Vũ Kiệt
- **MSSV:** 1150080100
- **Lớp:** 11_ĐH_CNPM2
- **Học phần:** An toàn và Bảo mật Hệ thống Thông tin
- **Video demo YouTube:** https://youtu.be/4olD5OnBaA8

## 2. Nội dung đã thực hiện
- Mở rộng pfSense thêm interface cô lập DNSLAB (10.9.0.1/24) cùng ruleset cách ly khỏi LAN-DOMAIN và WAN.
- Cấu hình DNS-SERVER BIND9 (10.9.0.10), máy VICTIM (10.9.0.100) và ATTACKER Kali (10.9.0.200).
- Thực hành các tình huống tấn công DNS nội bộ: chỉnh sửa hosts, Direct DNS Spoofing và DNS Cache Poisoning.
- Khôi phục cache/môi trường, phân tích biện pháp phòng thủ (DNSSEC, DNS COOKIE, tắt Promiscuous Mode) và trả lời 10 câu hỏi.

## 3. Kết quả thực hiện
- Hoàn thành dựng mạng DNSLAB, cấu hình BIND9, mô phỏng Local DNS Attack và trả lời 10 câu hỏi phân tích.

## 4. Tệp báo cáo trong thư mục
- `07_LAB8_LocalDNSAttack_1150080100_LeVuKiet.docx`
