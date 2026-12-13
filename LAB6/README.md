# LAB 6 - Xác thực Active Directory và chính sách truy cập trên pfSense

## 1. Thông tin sinh viên
- **Họ và tên:** Lê Vũ Kiệt
- **MSSV:** 1150080100
- **Lớp:** 11_ĐH_CNPM2
- **Học phần:** An toàn và Bảo mật Hệ thống Thông tin
- **Video demo YouTube:** https://youtu.be/-SFeQdvz9bY

## 2. Nội dung đã thực hiện
- Dựng mô hình mạng LAB 6 với 4 interface trên pfSense: WAN, MGMT (192.168.56.254), LAN (10.6.0.1) và DMZ (172.16.6.1).
- Tích hợp Active Directory (DC01 – lab6.test) qua LDAP và xác thực thành công tài khoản sv_a, sv_b.
- Cấu hình Captive Portal trên LAN dùng backend LDAP, tạo Alias và Schedule (LUNCH_WINDOW, WORK_HOURS, TEST_NOW).
- Thực hành đủ 7 kịch bản chính sách truy cập, đọc Firewall Log / State Table, xuất file cấu hình `config-pfSense*.xml` và trả lời 12 câu hỏi phân tích.

## 3. Kết quả thực hiện
- Hoàn thành 7/7 kịch bản chính sách truy cập, kiểm thử đạt toàn bộ bảng kết quả và đính kèm file backup cấu hình pfSense.

## 4. Tệp báo cáo trong thư mục
- `05_LAB6_AD_LDAP_CaptivePortal_1150080100_LeVuKiet.docx`
