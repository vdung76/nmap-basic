# nmap-basic
Nmap learning
 Nmap Basic Scan (Host Discovery & Port Scan)
Sử dụng Nmap để:
	•	Kiểm tra host có đang hoạt động không
	•	Quét port và xác định dịch vụ
 Công cụ sử dụng
	•	Nmap
	•	Kali Linux
 Các lệnh sử dụng
1. Kiểm tra host sống
   nmap -sn 10.1.1.77
   (host it up các máy đang hoạt động)
3. scan TCP
   nmap -sS 10.1.1.77
   (kiểm tra các TCP đang mở)
5. scan tất cả các post
   nmap -p- 10.1.1.77
   (quét full để kh bỏ sót)
7. Xác định service và version
   (xác định thiết bị và phiên bản)
   nmap -sV 10.1.1.77
8. scan full
   nmap -A 10.1.1.77
   (quét tất cả)
9. quét chi tiết
   nmap -sS -p- -V
   (toàn bộ và chi tiết quá trình)
10.Host: 10.1.1.77 → đang hoạt động
	 Các port: phần lớn bị filtered (no-response) do fire wall
11. TCP scan (-sS) dễ đọc và phổ biến hơn UDP
    UDP scan thường cho kết quả open|filtered do không có phản hồi rõ ràng
12. -A tiện nhưng nặng và dễ bị phát hiện
13. -p- giúp không bỏ sót port nhưng chạy chậm hơn
14. ----Tổng kết lại----
    nmap là công cụ quan trọng để scaning
    nên dùng từng bước để cho ra kết quả tốt hơn thay vì quét all
    
