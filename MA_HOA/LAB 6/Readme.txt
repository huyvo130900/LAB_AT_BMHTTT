
Họ tên: Võ Huỳnh Phúc Huy
MSSV: 1150080055
Lớp: 11_ĐH_THMT
Link video: Huy Võ Huỳnh Phúc - YouTube

Nội dung các bài


Bài 02 – Đối chiếu IP và MAC của gateway
Máy kết nối Wi-Fi ở nhà, IP 192.168.1.4, gateway 192.168.1.1. Chương trình network_scanner.py gửi gói ARP Request dạng broadcast để hỏi MAC của gateway và nhận được cc:71:90:40:a4:c0. Kiểm tra lại bằng lệnh arp -a thì thấy cùng địa chỉ này, chỉ khác là Windows ghi bằng dấu gạch ngang.

Bài 03 – Bắt gói TCP trên loopback
Chạy network_capture.py để bắt gói trên cổng 8080 trong 30 giây, trong lúc đó mở trang web bằng trình duyệt. Trình duyệt dùng cổng tạm 19243 để kết nối tới server. Ba gói đầu có cờ S, SA, A chính là bắt tay ba bước của TCP, sau đó mới tới gói PA chứa yêu cầu HTTP.

Bài 04 – Kiểm tra cổng trước và sau khi dừng server
Chương trình port_scanner.py quét ba cổng 80, 443 và 8080 trên máy. Khi server đang chạy thì cổng 8080 báo OPEN, tắt server thì chuyển sang CLOSED (refused) vì không còn chương trình nào lắng nghe, bật lại thì trở về OPEN. Hai cổng 80 và 443 không có dịch vụ nên lần nào cũng bị từ chối.

Bài 05 – Quan sát ping và chỉnh sửa bản sao ICMP
Chạy icmp_listen.py rồi ping 127.0.0.1 ba lần, bắt được ba cặp gói Echo Request (Type 8) và Echo Reply (Type 0) có cùng ID và số thứ tự. Gói đầu tiên được lưu vào icmp_original.pcap. Sau đó icmp_change.py đọc gói này, thay phần dữ liệu thành LAB6_MODIFIED và để Scapy tự tính lại độ dài và checksum. Dữ liệu ngắn đi 19 byte nên độ dài gói giảm từ 60 xuống 41 byte, hai checksum cũng đổi theo. Gói đã sửa chỉ được lưu ra file icmp_modified.pcap chứ không gửi lên mạng.

Bài 06 – Giám sát hệ thống
Dùng thư viện psutil để đo CPU, RAM, ổ đĩa và lưu lượng mạng. Chương trình monitor.py lấy ba mẫu, mỗi mẫu cách nhau 10 giây và ghi vào system_monitor.log. Kết quả đo được CPU khoảng 4 đến 19%, RAM khoảng 68%, ổ đĩa 89.9%. Hai số byte gửi và nhận là tổng cộng dồn từ lúc bật máy, muốn ra tốc độ thì lấy hiệu giữa hai mẫu chia cho thời gian.

Phần gửi thông báo qua Telegram cần có bot và token riêng nên làm theo nhánh ngoại tuyến. Chương trình monitor-bot-offline.py tạo ba bản tin gồm số thứ tự mẫu, CPU và RAM, mỗi bản tin cách nhau 60 giây, chỉ in ra màn hình chứ không gửi đi.

Phần mở rộng
Chương trình port_gui.py làm giao diện bằng Tkinter, có nút Quet để kiểm tra ba cổng giống Bài 04. Khi server chạy thì 8080 hiện OPEN, tắt server rồi bấm Quet lại thì hiện CLOSED (refused). Ngoài ra có thêm bản monitor-bot-offline-disk.py, mỗi bản tin có thêm dòng phần trăm ổ đĩa đang dùng.

