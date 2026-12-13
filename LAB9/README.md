# LAB 10 - Remote DNS Cache Poisoning

## 1. Thông tin sinh viên
- **Họ và tên:** Lê Vũ Kiệt
- **MSSV:** 1150080100
- **Lớp:** 11_ĐH_CNPM2
- **Học phần:** An toàn và Bảo mật Hệ thống Thông tin
- **Video demo YouTube:** https://youtu.be/WFsDAz2Wb5U

## 2. Nội dung đã thực hiện
- Tách máy Kali sang mạng riêng ATTACKNET (10.10.0.200/24) với Promiscuous Mode = Deny, chứng minh attacker không thể sniff mạng DNSLAB.
- Kiểm tra baseline BIND9 phân giải hợp lệ `www.example.lab10.test → 172.16.6.10`.
- Thực hiện Remote DNS Cache Poisoning theo cơ chế Kaminsky (đoán batch TXID với source port cố định 33333), bắt gói bằng tcpdump và kiểm chứng Victim bị điều hướng sang 10.10.0.200.
- Khôi phục BIND9, bật lại source-port randomization + recursion ACL (hardening) và trả lời đầy đủ 12 câu hỏi phân tích.

## 3. Kết quả thực hiện
- Hoàn thành toàn bộ 7 chặng thực nghiệm Remote DNS Cache Poisoning, khôi phục hardening và trả lời đủ 12 câu hỏi.

## 4. Tệp báo cáo trong thư mục
- `08_LAB10_RemoteDNSCachePoisoning_1150080100_LeVuKiet.docx`
