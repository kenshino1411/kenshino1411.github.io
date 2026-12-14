---
layout: post
title: "Ký sự đầu tiên: Bước chân vào ngành kỹ thuật điều khiển bay"
categories: [Engineer, Aviation, Control]
excerpt: "Những dòng chia sẻ đầu tiên về hành trình nghiên cứu và phát triển mã nguồn giải thuật điều khiển thiết bị bay tự hành (UAV/Drone)."
---

Xin chào các bạn ghé thăm trang cá nhân của mình! 🛰️

Trang blog này là nơi mình ghi chép và lưu trữ lại những trải nghiệm, kiến thức thực tế trong hơn một thập kỷ gắn bó với kỹ thuật điều khiển và phát triển hệ thống tự hành.

## Nghề Kỹ sư điều khiển (Control Engineer)

Khi nhắc đến nghề lập trình, nhiều người thường nghĩ đến phát triển web, mobile app hay AI trên đám mây. Nhưng đối với kỹ sư điều khiển hệ thống bay (UAV, QuadRotor, vệ tinh, tên lửa đẩy...):

> **Code của bạn điều khiển phần cứng trong thế giới thực.**  
> Mỗi dòng code đều gắn liền với mô hình Newton–Euler, sự bất định của sai lệch mô hình, sai số cảm biến và giới hạn của cơ cấu chấp hành nên hãy làm nó cẩn thận và tâm huyết. Mình đã từng nhìn sản phẩm rơi ngay trước mắt hay bay thẳng lên trời và rơi xuống như một khúc gỗ  chỉ vì sai lệch một tham số 'X', phát triển sản phẩm trong ngành hàng không vũ trụ chính là hành trình đi tìm 'X' giống tên của SpaceX. 

```c
// Ví dụ mô hình điều khiển PID góc nghiêng Roll/Pitch
float calculate_pid(PID_Controller *pid, float error, float dt) {
    pid->integral += error * dt;
    float derivative = (error - pid->prev_error) / dt;
    pid->prev_error = error;
    
    return (pid->Kp * error) + (pid->Ki * pid->integral) + (pid->Kd * derivative);
}
```

Để một thiết bị bay cất cánh, giữ thăng bằng và bay chính xác theo lộ trình trong điều kiện gió giật, hệ thống cần:
1. **Ước lượng trạng thái (State Estimation):** Lọc Kalman mở rộng (EKF) để dung hợp dữ liệu con quay hồi chuyển, gia tốc kế, từ kế, khí áp kế và GPS.
2. **Giải thuật điều khiển (Control Loop):** Chạy ở tần số cao (200Hz - 1000Hz) với độ trễ cực thấp trên vi điều khiển nhúng.
3. **An toàn & Dự phòng (Fail-safe):** Tự động phát hiện lỗi cảm biến, mất sóng truyền tín hiệu và kích hoạt hạ cánh khẩn cấp.

---

## Chặng đường tiếp theo

Mình sẽ tiếp tục chia sẻ các bài viết kỹ thuật chuyên sâu hơn về:
* Thiết kế bộ ước lượng trạng thái với EKF trên UAV
* Cấu trúc phần mềm nhúng điều khiển thời gian thực (RTOS, PX4)
* Những bài học xương máu trong quá trình bay thử nghiệm (Flight Test)

Rất vui được kết nối cùng các anh em kỹ sư, nhà nghiên cứu và những ai chung niềm đam mê với bầu trời và công nghệ hàng không vũ trụ!
