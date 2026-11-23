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

