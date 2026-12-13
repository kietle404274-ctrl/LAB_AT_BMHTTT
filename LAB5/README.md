# LAB 5 - Thiết lập mô hình tường lửa pfSense

## 1. Thông tin sinh viên
- **Họ và tên:** Lê Vũ Kiệt
- **MSSV:** 1150080100
- **Lớp:** 11_ĐH_CNPM2
- **Học phần:** An toàn và Bảo mật Hệ thống Thông tin
- **Video demo YouTube:** https://www.youtube.com/watch?v=ddLmZQZVMIA

## 2. Nội dung đã thực hiện
- Dựng tường lửa pfSense 3 card mạng: WAN, LAN (10.0.0.0/8) và DMZ (172.16.0.0/16).
- Cấu hình Windows Server Domain Controller (10.0.0.2/8), DNS Forwarder và truy cập WebGUI pfSense.
- Kiểm tra Outbound NAT, chuẩn hóa ruleset LAN và kiểm thử bật/tắt rule kết hợp Reset States.
- Thiết lập các tình huống Firewall: chặn ICMP vẫn cho Web/DNS, giới hạn 1 host ra Internet, cô lập DMZ khỏi LAN và Port Forward WAN → DMZ.

## 3. Kết quả thực hiện
- Hoàn thành mô hình tường lửa pfSense 3 vùng mạng WAN – LAN – DMZ và kiểm thử các rule bảo vệ.

## 4. Tệp báo cáo trong thư mục
- `04_LAB5_TuongLuaPfSense_1150080100_LeVuKiet.docx`
