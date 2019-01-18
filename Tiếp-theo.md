14.Vì ros được viết bằng C ++, projectSTM32 cần C và C ++ và chúng tôi thêm đường dẫn của tệp kiểu dữ liệu.
![21](https://github.com/annhan/rosserial/blob/master/21.png)
![22](https://github.com/annhan/rosserial/blob/master/22.png)
15. Tạo một nút đăng ký và một nút xuất bản trong tệp mainpp.cpp, giống hệt như ros trong PC. Tệp mainpp.h cần được thêm vào để biên dịch với các quy tắc biên dịch C.
![23](https://github.com/annhan/rosserial/blob/master/23.png)
![24](https://github.com/annhan/rosserial/blob/master/24.png)
16. Sau đó, chúng ta gọi hàm mainpp.cpp trong tệp main.c, hãy nhớ thêm tệp tiêu đề của mainpp.cpp
![25](https://github.com/annhan/rosserial/blob/master/25.png)
![26](https://github.com/annhan/rosserial/blob/master/26.png)
17. Sau khi biên dịch, chúng ta có thể thấy rằng quá trình biên dịch đã được thông qua, nhưng có 15 cảnh báo, đừng hoảng sợ, điều này là do sự hỗ trợ của keil cho C ++ không tốt lắm, nhưng nó không ảnh hưởng đến việc sử dụng của chúng ta. Chúng tôi cần chặn các cảnh báo vì chúng tôi không thể để người khác nghĩ rằng đó là cảnh báo vì mã của chúng tôi không được viết tốt.
![27](https://github.com/annhan/rosserial/blob/master/27.png)
![28](https://github.com/annhan/rosserial/blob/master/28.png)
18. Biên dịch lại sau khi bỏ qua cảnh báo, một lần nữa mã hoàn hảo cho 0 Lỗi (s), 0 Cảnh báo (s)
![29](https://github.com/annhan/rosserial/blob/master/29.png)
19. Chúng tôi ghi mã vào MCU và kiểm tra cổng nối tiếp với PC để xem liệu chúng tôi có thể thấy hiệu ứng mà chúng tôi muốn hay không. Đầu tiên, đừng quên tăng quyền truy cập cổng nối tiếp, sau đó chạy nút Rosserial.
![30](https://github.com/annhan/rosserial/blob/master/30.png)
20. Nếu đổi loại chip thì cần khai báo lại.
![34](https://github.com/annhan/rosserial/blob/master/34.png)