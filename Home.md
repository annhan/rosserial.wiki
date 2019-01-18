Vai trò của rosserial
Nếu bạn đã sử dụng ros, bạn sẽ hiểu cơ chế giao tiếp đặc biệt của ros và giao tiếp thông qua xuất bản chủ đề và đăng ký. 
Đôi khi chúng tôi cần liên lạc từ cổng nối tiếp của PC với MCU. Tôi đã cố gọi trực tiếp cổng nối tiếp và STM32 để truyền dữ liệu, nhưng dữ liệu rất khó xử lý. Đây cũng là một điều rất rắc rối khi tự đặt giao thức. Nếu bạn có thể bắt chước ros trực tiếp trên STM32 để xuất bản hoặc đăng ký chủ đề và có thể sử dụng loại dữ liệu ros tốt. 
Tôi đã từng thấy một hướng dẫn về chuyển hướng của người chơi sang arduino trên trang web chính thức của ros. Khi chuyển thành công, bạn có thể sử dụng arduino làm nút để đăng ký trực tiếp chủ đề trên mạng truyền thông ros hoặc bạn có thể đăng trực tiếp chủ đề lên mạng truyền thông của ros, nhưng đó là một hố. Trang web chính thức của ros không đưa ra hướng dẫn ghép STM32. 
Ngoài ra còn có một số hack lớn trên Internet đã được chuyển đến thư viện chuẩn, nhưng văn bản không rõ ràng. Tôi đã mất rất nhiều nỗ lực để hiểu và buộc chuyển mã đến thư viện HAL, và cuối cùng nó có thể được sử dụng, nhưng mã này trông rất kinh tởm. Cho đến hôm nay, tôi đã tìm thấy một phương pháp chuyển rất đơn giản, có thể làm cho mã rất đẹp. Để cho mọi người bước lên hố, tôi sẽ viết quy trình cấy ghép để bạn tham khảo.

Các chức năng cần được thực hiện
Chúng tôi xuất bản một dữ liệu std_mss :: Kiểu chuỗi từ phía PC với chủ đề pc_to_stm32. MCU đăng ký chủ đề và xuất bản dữ liệu thông qua chủ đề stm32_to_pc.

Các bước thực hiện
**1. Xây dựng một dự án với CUBEMX**

![1](https://github.com/annhan/rosserial/blob/master/20181205222133258.png)

**2.Chọn loại chip**

![2](https://github.com/annhan/rosserial/blob/master/2.png)

**3.Cài đặt phần cứng RCC, SYS, TIM2, USART**

![3](https://github.com/annhan/rosserial/blob/master/3.png)

![4](https://github.com/annhan/rosserial/blob/master/4.png)

**4.Cài đặt tần số 64MHZ**

![5](https://github.com/annhan/rosserial/blob/master/5.png)

**5. Cài đặt thông số Serial là 57600**

![6](https://github.com/annhan/rosserial/blob/master/6.png)

![7](https://github.com/annhan/rosserial/blob/master/7.png)

**6. Chỉnh cổng DMA**

![8](https://github.com/annhan/rosserial/blob/master/8.png)

![9](https://github.com/annhan/rosserial/blob/master/9.png)

**7.Bật interrup UART**

![10](https://github.com/annhan/rosserial/blob/master/10.png)

![11](https://github.com/annhan/rosserial/blob/master/11.png)

**8. Thông Số của project**

![12](https://github.com/annhan/rosserial/blob/master/12.png)

![13](https://github.com/annhan/rosserial/blob/master/13.png)

![14](https://github.com/annhan/rosserial/blob/master/14.png)

**9.Click OK->CUBEMX sẽ tạo ra dự án, nhưng đừng vội mở, hayz nhấn close trước.**

![15](https://github.com/annhan/rosserial/blob/master/15.png)

**10. **Sao chép RosLibs vào thư mục dự án. Thư mục này được tạo bởi quá trình chuyển arduino. Nó lưu trữ các loại tin nhắn khác nhau của ROS, thuận tiện cho chúng tôi gọi sau. Mục đích của việc chuyển này là để Những loại dữ liệu có thể được gọi trực tiếp. Thư mục này có thể được lấy từ các tập tin tôi chia sẻ, hoặc tham khảo trang web chính thức của hướng dẫn Arduino.

![16](https://github.com/annhan/rosserial/blob/master/16.png)

**11.Tạo ba tệp trong thư mục MDK-ARM.**

![17](https://github.com/annhan/rosserial/blob/master/17.png)

**12. Thêm các tệp vào project**

![18](https://github.com/annhan/rosserial/blob/master/18.png)

![19](https://github.com/annhan/rosserial/blob/master/19.png)

**13. Nếu thêm thành công thì project sẽ xuất hiện các file này như hình.**

![20](https://github.com/annhan/rosserial/blob/master/20.png)