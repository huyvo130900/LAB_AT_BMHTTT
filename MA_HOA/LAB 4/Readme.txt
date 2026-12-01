Họ tên: Võ Huỳnh Phúc Huy
MSSV: 1150080055
Lớp: 11_ĐH_THMT
Link video: Huy Võ Huỳnh Phúc - YouTube

Nội dung các bài
Bài 3.1 — RSA chạy ở cửa sổ Output
Chương trình RSADemo nhận kích thước khóa và bản rõ từ bàn phím, rồi in ra thời gian tạo khóa, độ dài khóa công khai, giới hạn bản rõ, bản mã dạng Base64 và kết quả giải mã.

Kết quả đo được trên máy thực hành như sau. Với khóa 2048 bit, chương trình tạo cặp khóa trong 290 mili giây, khóa công khai Base64 dài 392 ký tự, giới hạn bản rõ 190 byte và bản mã dài 344 ký tự. Với khóa 3072 bit, thời gian tạo khóa tăng lên 693 mili giây, khóa công khai dài 564 ký tự, giới hạn bản rõ nâng lên 318 byte và bản mã dài 512 ký tự. Như vậy tăng kích thước khóa lên một bậc làm thời gian tạo khóa tăng khoảng hai phẩy bốn lần, đổi lại giới hạn bản rõ và độ an toàn đều cao hơn.

Cần lưu ý thời gian tạo khóa dao động khá mạnh giữa các lần chạy, vì thuật toán phải dò số nguyên tố một cách ngẫu nhiên. Vì vậy nên chạy vài lần rồi lấy giá trị tiêu biểu thay vì tin vào một lần đo duy nhất.

Giới hạn bản rõ được tính bằng số byte của modulus trừ đi 66 byte dành cho phần đệm OAEP-SHA256. Khóa 2048 bit tương ứng 256 byte nên còn lại 190 byte, còn khóa 3072 bit tương ứng 384 byte nên còn lại 318 byte. Đây là giới hạn tính theo byte chứ không phải ký tự, nên với văn bản tiếng Việt có dấu, nơi mỗi ký tự chiếm hai đến ba byte, chỉ cần khoảng bảy mươi tới chín mươi ký tự là đã vượt ngưỡng.
Nội dung các bài

Bài 4.1 — Trao đổi khóa Diffie–Hellman giữa Alice và Bob

Alice sinh cặp khóa và ghi khóa công khai ra A.pub. Bob đọc A.pub để dùng chung tham số p, g rồi ghi khóa của mình ra B.pub. Mỗi bên đọc khóa công khai của bên kia và tự tính ra bí mật chung, không cần gửi thêm gì.

Kết quả đo được trên máy thực hành như sau. Với khóa 2048 bit, bí mật chung mỗi bên tính ra dài 256 byte, vân tay SHA-256 của hai bên đều là ABBBBF0E53AFDC1E, khóa DES rút ra của hai bên đều là C42C67B3E7556A8F dài 8 byte. Giá trị này đổi sau mỗi lần sinh khóa vì khóa riêng chọn ngẫu nhiên, nhưng hai bên thì luôn bằng nhau.

Form frm_DESCS chứng minh hai khóa thật sự trùng: mã hóa bằng khóa Alice rồi giải mã bằng khóa Bob vẫn ra đúng bản rõ. Sửa một ký tự trong ô khóa thì báo giải mã thất bại.

Thứ tự bấm nút là bắt buộc, vì Bob cần A.pub để dùng chung p, g. Nếu Alice sinh lại khóa sau khi Bob đã đọc thì hai vân tay khác nhau mà chương trình không báo lỗi gì, chỉ lặng lẽ cho ra kết quả sai. Chỉ khóa công khai và khóa DES được ghi vào thư mục data_lab4; khóa riêng luôn nằm trong bộ nhớ.

Bài 4.2 — Diffie–Hellman trên kênh TCP Socket

Cùng giao thức trên nhưng chạy qua mạng. Server nghe ở cổng 12345, gửi khóa công khai trước, client đáp lại bằng khóa của mình, hai bên tự tính bí mật chung rồi băm ra khóa AES 16 byte. Mọi thông điệp sau đó mã hóa bằng AES-GCM. Bắt tay thành công khi vân tay khóa AES hai bên trùng nhau và server giải mã đúng từng ký tự client gõ, kể cả tiếng Việt có dấu. Mỗi lần kết nối lại sinh khóa mới nên vân tay khác lần trước, đây là đúng chứ không phải lỗi.

Lưu lịch sử bằng SQL Server

Thao tác của cả hai bài ghi vào bảng dbo.EventHistory, gồm tác nhân, tên thao tác và kết quả, cố ý không lưu bản rõ hay khóa. Kết nối bằng lab4_user qua cổng 1433 thành công tới Microsoft SQL Server 15.00.2000, chạy được cả SELECT lẫn INSERT.
