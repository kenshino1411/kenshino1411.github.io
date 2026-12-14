---
layout: post
title: "Tổng quan về Hệ thống Điều khiển Tư thế và Quỹ đạo Vệ tinh (AOCS/ADCS)"
categories: [Satellite, Aerospace, AOCS, Control]
excerpt: "Khám phá kiến trúc vòng kín, phân hệ cảm biến, cơ cấu chấp hành và các chế độ vận hành cốt lõi của Hệ thống Điều khiển Tư thế và Quỹ đạo Vệ tinh (AOCS)."
---

Hệ thống Điều khiển Tư thế và Quỹ đạo (**AOCS** - *Attitude and Orbit Control System*) là "bộ não định hướng" của mọi vệ tinh, đóng vai trò sống còn trong việc duy trì ổn định không gian, hướng chính xác tải trọng (*payload*) về mục tiêu và giữ vệ tinh đi đúng quỹ đạo thiết kế trong suốt vòng đời hoạt động.

Dưới đây là bài viết tổng quan chi tiết về kiến trúc, nguyên lý hoạt động và các chế độ vận hành của hệ thống AOCS hiện đại.

---

## 🛰️ Tổng quan về Hệ thống AOCS

Trong môi trường không gian khắc nghiệt, vệ tinh liên tục chịu tác động của các lực và mô-men nhiễu loạn như khí quyển tầng cao, áp suất bức xạ mặt trời, từ trường Trái Đất và dị thường trọng trường. Nếu không có AOCS, vệ tinh sẽ nhanh chóng bị quay tự do (*tumbling*), mất liên lạc với trạm mặt đất, tấm pin mặt trời không thể hướng về Mặt Trời để sạc điện, và camera/ăng-ten không thể ngắm trúng mục tiêu.

Hệ thống AOCS giải quyết hai bài toán cốt lõi:

* **Điều khiển tư thế (Attitude Determination and Control - ADCS):** Xác định và kiểm soát hướng quay của vệ tinh quanh khối tâm (3 trục Roll, Pitch, Yaw).
* **Điều khiển quỹ đạo (Orbit Control):** Xác định vị trí và thực hiện các xung đẩy để hiệu chỉnh độ cao, độ nghiêng và duy trì vị trí quỹ đạo (*station-keeping*).

---

## ⚙️ 1. Kiến trúc Vòng kín của Hệ thống AOCS

Hệ thống AOCS hoạt động theo nguyên lý điều khiển vòng kín (*Closed-loop Control*) gồm 3 phân hệ chính:

$$\text{Cảm biến (Sensors)} \longrightarrow \text{Bộ xử lý \& Thuật toán (OBC \& Software)} \longrightarrow \text{Cơ cấu chấp hành (Actuators)}$$

### 🔍 A. Phân hệ Cảm biến (Sensors) — "Giác quan" của vệ tinh

Các cảm biến đo đạc các vector tham chiếu trong không gian và vận tốc góc của vệ tinh:

* **Cảm biến Mặt Trời (Sun Sensors):** Đo góc hướng tới Mặt Trời, cung cấp dữ liệu thô hoặc tinh với độ tin cậy cao, đặc biệt quan trọng trong chế độ an toàn (*Safe Mode*).
* **Từ kế (Magnetometers):** Đo cường độ và hướng của từ trường Trái Đất (thường dùng cho vệ tinh quỹ đạo thấp - LEO).
* **Cảm biến Chân trời / Trái Đất (Earth/Horizon Sensors):** Sử dụng tia hồng ngoại để xác định rìa bức xạ của Trái Đất, giúp tính toán góc nghiêng Roll và Pitch.
* **Cảm biến Sao (Star Trackers):** Chụp ảnh bầu trời sao và đối chiếu với danh mục sao (*Star Catalog*) trong bộ nhớ để xác định tư thế 3 trục dưới dạng Quaternion với độ chính xác cực cao (cấp độ giây cung - *arcseconds*).
* **Cảm biến Quán tính (IMU / Gyroscopes):** Đo vận tốc góc quay tức thời trên 3 trục (sử dụng công nghệ MEMS, FOG hoặc RLG), giúp duy trì thông tin tư thế liên tục ngay cả khi các cảm biến quang học bị che khuất.
* **Bộ thu GNSS (GPS/Galileo/GLONASS):** Cung cấp vị trí, vận tốc quỹ đạo và xung thời gian đồng bộ (*PPS*) chính xác cho vệ tinh LEO.

---

### 🧠 B. Thuật toán Xác định và Điều khiển (GNC Algorithms) — "Bộ não"

Phần mềm AOCS chạy trên máy tính trên khoang (*On-Board Computer - OBC*) thực hiện 3 tác vụ theo thời gian thực:

1. **Xác định tư thế (Attitude Determination):** Kết hợp các phép đo vector (hướng Mặt Trời, từ trường, sao) thông qua các thuật toán giải bài toán Wahba (như TRIAD, QUEST, SVD) và lọc nhiễu kết hợp với dữ liệu con quay hồi chuyển bằng Bộ lọc Kalman Mở rộng Dạng nhân (**MEKF** - *Multiplicative Extended Kalman Filter*).
2. **Dẫn đường và Quỹ đạo (Orbit Determination & Guidance):** Tích hợp phương trình chuyển động quỹ đạo để dự đoán vị trí và sinh quỹ đạo/tư thế tham chiếu (*Target Quaternion & Angular Velocity*) cho từng nhiệm vụ.
3. **Luật điều khiển & Phân bổ điều khiển (Control Law & Allocation):** Sử dụng các bộ điều khiển (PD/PID dựa trên sai số Quaternion, LQR, hoặc Sliding Mode) để tính toán mô-men điều khiển cần thiết, sau đó phân bổ lệnh điều khiển tối ưu tới hệ thống bánh đà hoặc động cơ đẩy.

---

### 🚀 C. Cơ cấu Chấp hành (Actuators) — "Cơ bắp" của vệ tinh

Để xoay vệ tinh hoặc thay đổi quỹ đạo, AOCS sử dụng hai nhóm cơ cấu chấp hành:

#### 1. Cơ cấu Trao đổi Động lượng (Momentum Exchange Devices)
* **Bánh đà phản ứng (Reaction Wheels - RW):** Gồm 3 hoặc 4 bánh đà (cấu hình tứ diện/kim tự tháp để dự phòng lỗi). Khi động cơ tăng/giảm tốc độ bánh đà, vệ tinh sẽ quay ngược chiều lại theo định luật bảo toàn mô-men động lượng, cho phép điều khiển tư thế cực kỳ chính xác mà không tốn nhiên liệu.
* **Con quay điều khiển mô-men (Control Moment Gyros - CMG):** Tạo ra mô-men xoắn rất lớn bằng cách thay đổi góc nghiêng trục quay của bánh đà đang quay tốc độ cao, phù hợp cho các vệ tinh quan sát Trái Đất cần đảo hướng (*agile slew*) cực nhanh.

#### 2. Cơ cấu Tạo Mô-men Ngoại lực & Lực đẩy (External Torque & Thrusters)
* **Cuộn từ (Magnetorquers - MTQ):** Tạo ra mô-men từ tương tác với từ trường Trái Đất. Dùng để giảm tốc độ quay ban đầu (*Detumbling*) và xả bão hòa động lượng (*Momentum Dumping/Desaturation*) cho bánh đà phản ứng.
* **Động cơ đẩy (Thrusters):** Sử dụng khí lạnh (*Cold gas*), nhiên liệu hóa học (*Hydrazine, Green propellant*) hoặc lực đẩy điện/ion (*Hall-effect, FEEP*) để thay đổi vận tốc ($\Delta V$) phục vụ nâng hạ quỹ đạo, tránh va chạm rác vũ trụ và hỗ trợ kiểm soát tư thế.

---

## 🔄 2. Các Chế độ Hoạt động Điển hình (AOCS Modes)

Một hệ thống AOCS tiêu chuẩn được thiết kế dưới dạng máy trạng thái hữu hạn (*Finite State Machine*) đi qua các chế độ từ lúc tách khỏi tên lửa đẩy đến khi thực hiện nhiệm vụ:

| Chế độ (Mode) | Mục tiêu chính | Cảm biến & Cơ cấu chấp hành chủ đạo |
| :--- | :--- | :--- |
| **1. Detumbling** *(Giảm tốc quay)* | Triệt tiêu vận tốc góc lớn ngay sau khi vệ tinh tách khỏi tên lửa đẩy. | Gyro + Magnetometer $\rightarrow$ Magnetorquers (Thuật toán B-dot) hoặc Thrusters |
| **2. Sun-Acquisition / Safe Mode** | Đưa tấm pin mặt trời hướng thẳng về Mặt Trời để đảm bảo nguồn điện khi mới khởi động hoặc khi có sự cố. | Sun Sensors + Gyro + Magnetometer $\rightarrow$ Reaction Wheels / Magnetorquers |
| **3. Nominal / Nadir Pointing** | Giữ vệ tinh hướng ổn định về tâm Trái Đất (Nadir) để duy trì liên lạc hoặc quan sát diện rộng. | Star Tracker + IMU + GNSS $\rightarrow$ Reaction Wheels + Magnetorquers |
| **4. Target Tracking / Mission Mode** | Xoay vệ tinh bám theo mục tiêu cụ thể dưới mặt đất (chụp ảnh độ phân giải cao, truyền dữ liệu băng thông rộng). | Star Tracker + High-grade IMU $\rightarrow$ Reaction Wheels / CMGs |
| **5. Orbit Maneuver** *(Chế độ $\Delta V$)* | Hướng đầu phun động cơ theo đúng vector lực đẩy để nâng hạ quỹ đạo hoặc tránh va chạm. | Star Tracker + IMU + GNSS $\rightarrow$ Thrusters + Reaction Wheels |

---

## ⚠️ 3. Những Thách thức Kỹ thuật Cốt lõi trong Thiết kế AOCS

Khi thiết kế hoặc kiểm thử hệ thống AOCS thực tế, có 3 thách thức kỹ thuật quan trọng quyết định chất lượng của hệ thống:

1. **Bão hòa động lượng (Wheel Saturation):**  
   Do các mô-men nhiễu môi trường tích lũy theo một chiều, bánh đà phản ứng sẽ tăng tốc dần đến giới hạn vật lý vòng quay (RPM). Hệ thống AOCS bắt buộc phải có thuật toán *Momentum Management* sử dụng Magnetorquers hoặc Thrusters để "xả" động lượng mà không làm ảnh hưởng đến độ chính xác hướng của vệ tinh.

2. **Độ trễ và Đồng bộ thời gian (Latency & Time-tagging):**  
   Dữ liệu từ Star Tracker hoặc GNSS thường có độ trễ xử lý từ vài chục đến hàng trăm mili-giây so với IMU. Phần mềm AOCS cần cơ chế bộ đệm trạng thái (*State/Sensor Buffer*) và đồng bộ xung thời gian phần cứng (*PPS*) để tránh hiện tượng mất ổn định vòng điều khiển.

3. **Quản lý Lỗi, Cô lập và Phục hồi (FDIR - Fault Detection, Isolation, and Recovery):**  
   Trong không gian không thể sửa chữa vật lý, AOCS phải tự động phát hiện dữ liệu cảm biến dị thường (ví dụ: Star Tracker bị lóa bởi Mặt Trời/Mặt Trăng, bánh đà bị kẹt ma sát), lập tức chuyển sang thiết bị dự phòng (*Redundancy*) hoặc đưa vệ tinh về *Safe Mode* an toàn để đợi lệnh từ mặt đất.

---

## 🌌 Lời kết

Hệ thống AOCS là sự kết hợp tinh tế giữa cơ học quỹ đạo, động lực học vật rắn, giải thuật lọc thống kê hiện đại và kỹ thuật nhúng thời gian thực độ tin cậy cao. Làm chủ được AOCS chính là chìa khóa để một vệ tinh có thể sống sót và thực thi thành công sứ mệnh trong vũ trụ.
