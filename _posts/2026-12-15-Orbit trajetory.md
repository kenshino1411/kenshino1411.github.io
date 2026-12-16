---
layout: post
title: "Thiết kế quỹ đạo vệ tinh tầm thấp (LEO)"
categories: [Satellite, Aerospace, AOCS, Control]
excerpt: "Phân tích cơ học quỹ đạo LEO, các nguồn nhiễu loạn J2 và cản khí quyển, nguyên lý quỹ đạo đồng bộ Mặt Trời (SSO), quỹ đạo lặp vết RGT, quỹ đạo đóng băng và đề xuất kiến trúc chòm vệ tinh giám sát khu vực."
---

Thiết kế quỹ đạo cho vệ tinh tầm thấp (**LEO** - *Low Earth Orbit*) là bước đi nền tảng quyết định hiệu năng tải trọng quan sát, điều kiện năng lượng quang điện, tầm phủ sóng mặt đất và tuổi thọ hoạt động của toàn bộ sứ mệnh không gian.

Bài viết này đi sâu vào phân tích lý thuyết cơ học quỹ đạo, các mô hình nhiễu loạn đặc trưng trong không gian LEO, phương pháp tính toán quỹ đạo đồng bộ Mặt Trời (**SSO**), quỹ đạo lặp vết mặt đất (**RGT**), quỹ đạo đóng băng (*Frozen Orbit*) và kiến trúc chòm vệ tinh hỗn hợp tối ưu cho giám sát khu vực Đông Nam Á & Biển Đông.

---


## 1. Cơ Sở Cơ Học Quỹ Đạo Và Nhiễu Loạn LEO

### 1.1. Các phần tử quỹ đạo Kepler (Classical Orbital Elements - COE)
Một quỹ đạo vệ tinh quanh Trái Đất được xác định bởi bộ 6 thông số hình học và thời gian:
*   $a$: Bán trục lớn (Semi-major axis), xác định kích thước quỹ đạo và chu kỳ chuyển động.
*   $e$: Độ lệch tâm (Eccentricity), xác định hình dạng hình học (đối với LEO thường chọn $e \approx 0$ để bảo đảm độ cao đồng đều).
*   $i$: Độ nghiêng quỹ đạo (Inclination), góc giữa mặt phẳng quỹ đạo và mặt phẳng xích đạo Trái Đất.
*   $\Omega$: Kinh độ điểm nút lên (Right Ascension of Ascending Node - RAAN).
*   $\omega$: Argument of Perigee (Góc cận điểm), góc giữa điểm nút lên và điểm cận địa.
*   $\nu$ (hoặc $M$): Góc dị thường thực / trung bình (True/Mean Anomaly), xác định vị trí vệ tinh trên quỹ đạo tại một thời điểm $t$.

Chu kỳ quỹ đạo cơ bản (không tính nhiễu) được tính theo định luật Kepler III:
$$T = 2\pi \sqrt{\frac{a^3}{\mu}}$$
Trong đó $\mu = G \cdot M_{\oplus} \approx 398600.4418 \text{ km}^3/\text{s}^2$ là thông số hấp dẫn chuẩn của Trái Đất.

---

### 1.2. Nhiễu loạn chính trong không gian LEO
Quỹ đạo LEO chịu ảnh hưởng chi phối bởi hai nguồn nhiễu loạn chính:
1.  **Nhiễu loạn hình học Trái Đất dẹt ($J_2$ Perturbation):** Trái Đất có dạng hình cầu phình ở xích đạo ($J_2 \approx 1.08263 \times 10^{-3}$). Nhiễu loạn này gây ra:
    *   Sự quay tiến động của đường điểm nút ($\dot{\Omega}$):
        $$\dot{\Omega} = -\frac{3}{2} J_2 \left(\frac{R_{\oplus}}{p}\right)^2 n \cos(i)$$
    *   Sự quay dịch chuyển của điểm cận địa ($\dot{\omega}$):
        $$\dot{\omega} = \frac{3}{4} J_2 \left(\frac{R_{\oplus}}{p}\right)^2 n (5\cos^2(i) - 1)$$
    *   Trong đó: $R_{\oplus} \approx 6378.137\text{ km}$, $p = a(1 - e^2)$ là bán thông số tiêu cự (semi-latus rectum), và $n = \sqrt{\mu / a^3}$ là chuyển động trung bình (mean motion).
2.  **Lực cản khí quyển (Atmospheric Drag):** Gây suy giảm bán trục lớn $a$ và làm tròn quỹ đạo ($e \to 0$):
    $$a_{drag} = -\frac{1}{2} \rho \left(\frac{C_D A}{m}\right) v_{rel}^2$$
    Với độ cao dưới $400\text{ km}$, lực cản khí quyển đòi hỏi hệ thống đẩy bù suy hao (propulsion orbit maintenance) hoặc giới hạn thời gian sống của vệ tinh.

---

## 2. Quỹ Đạo Đồng Bộ Mặt Trời (Sun-Synchronous Orbit - SSO)

### 2.1. Nguyên lý đồng bộ Mặt Trời
Quỹ đạo đồng bộ Mặt Trời (SSO) là quỹ đạo có tốc độ tiến động của điểm nút bằng đúng tốc độ quay trung bình của Trái Đất quanh Mặt Trời ($\dot{\Omega} \approx 0.9856^\circ/\text{ngày} \approx 1.991 \times 10^{-7}\text{ rad/s}$):
$$\dot{\Omega}_{SSO} = \frac{360^\circ}{365.2422 \text{ ngày}} \approx 1.99106 \times 10^{-7} \text{ rad/s}$$

Từ công thức nhiễu loạn $J_2$, ta rút ra điều kiện thiết kế độ nghiêng $i$ phụ thuộc vào bán trục lớn $a$:
$$\cos(i) = -\frac{2}{3} \frac{\dot{\Omega}_{SSO}}{J_2 n} \left(\frac{p}{R_{\oplus}}\right)^2$$
Vì $\dot{\Omega}_{SSO} > 0$ và $J_2 > 0$, ta luôn có $\cos(i) < 0$, nghĩa là quỹ đạo SSO **luôn là quỹ đạo nghịch hành** ($90^\circ < i < 180^\circ$, thông thường $i \approx 96^\circ - 99^\circ$ đối với dải độ cao $500 - 900\text{ km}$).

```
                     Mặt Trời
                        │
                        ▼
                 ┌──────────────┐
                 │  Góc Chiếu   │
                 │   Cố Định    │
                 └──────┬───────┘
                        │
              ┌─────────┴─────────┐
              │                   │
         [Vệ tinh SSO]       [Vệ tinh SSO]
         Vệt bay qua cực    Góc chiếu sáng
         (Near-polar)       không đổi quanh năm
```

### 2.2. Lựa chọn góc vượt qua xích đạo (Local Time of Ascending Node - LTAN)
*   **Quang học quan sát Trái Đất (Optical Imaging):**
    *   *LTAN 10:30 AM hoặc 13:30 PM:* Cung cấp góc chiếu sáng mặt trời (Sun Elevation Angle) tối ưu, hạn chế bóng đổ quá dài nhưng tránh mây đối lưu nhiệt ban trưa.
*   **Radar khẩu độ tổng hợp (SAR) và Vệ tinh thu thập tín hiệu viễn thông (SIGINT):**
    *   *Quỹ đạo Bình minh - Hoàng hôn (Dawn-Dusk Orbit, LTAN 06:00 AM / 18:00 PM):* Vệ tinh bay dọc theo ranh giới ngày - đêm (terminator). 
    *   *Lợi thế:* Tấm pin mặt trời nhận quang năng liên tục $100\%$ không bị Trái Đất che khuất (zero-eclipse), giảm kích thước ắc quy, rất phù hợp cho tải trọng tiêu thụ công suất lớn như SAR.

---

## 3. Thiết Kế Quỹ Đạo Giám Sát Đông Nam Á Và Miền Nam Trung Quốc

### 3.1. Phân tích bài toán địa lý & yêu cầu nhiệm vụ
*   **Phạm vi mục tiêu:** 
    *   Vĩ độ: $0^\circ \text{ (Xích đạo)}$ đến khoảng $26^\circ\text{ N}$ (Bao trùm toàn bộ ASEAN, Biển Đông, eo biển Malacca, Đài Loan và miền Nam Trung Quốc: Quảng Đông, Quảng Tây, Vân Nam, Hải Nam).
    *   Kinh độ: $95^\circ\text{ E}$ đến $125^\circ\text{ E}$.
*   **Thách thức khi dùng quỹ đạo cực/SSO ($i \approx 98^\circ$):** 
    *   Tại vĩ độ thấp ($0^\circ - 20^\circ$), khoảng cách giữa các vệt quét kề nhau (ground track cross-track separation) lớn nhất trên bề mặt Trái Đất.
    *   Một vệ tinh SSO đơn lẻ sẽ mất **3 đến 5 ngày** mới có thể quay lại cùng một góc quan sát hẹp (nadir revisit).

```
Vĩ độ (N)
▲
│    [Miền Nam TQ: 20°N - 25°N]
├─────────────────────────────────────────────
│    [Biển Đông & ĐNA Lục địa: 10°N - 20°N]    <-- VÙNG MỤC TIÊU ƯU TIÊN
├─────────────────────────────────────────────
│    [ĐNA Hải đảo & Malacca: 0°N - 10°N]
┴─────────────────────────────────────────────► Kinh độ (E)
   95°E                 110°E               125°E
```

---

### 3.2. Phương án Quỹ đạo Nghiêng Trung bình (Low/Mid Inclination Orbit - LIO/MIO)
Để tối đa hóa thời gian bay qua khu vực mục tiêu, độ nghiêng quỹ đạo nên được chọn xấp xỉ vĩ độ cao nhất của dải quan sát:
$$i \approx \phi_{max} + \arcsin\left(\frac{R_{\oplus}}{R_{\oplus} + h} \sin(\eta_{max})\right)$$
Trong đó $\eta_{max}$ là góc ngắm lệch tâm tối đa của cảm biến (sensor roll/tilt capability).

*   **Lựa chọn $i = 20^\circ - 30^\circ$:**
    *   Quỹ đạo không bay qua các vùng cực vô ích, tập trung $100\%$ các vòng quay trong dải vĩ độ $[-25^\circ, +25^\circ]$.
    *   Tại điểm quay đầu (turning points) gần cực biên vĩ độ ($20^\circ - 25^\circ\text{ N}$), vận tốc biểu kiến theo phương vĩ độ bằng $0$ ($v_\phi \to 0$), làm tăng đáng kể thời gian quan sát trên khu vực miền Nam Trung Quốc và phía Bắc Biển Đông.
    *   **Tần suất bay qua:** Vệ tinh có thể quan sát khu vực mục tiêu từ 4 đến 6 lần mỗi ngày đối với một vệ tinh duy nhất.

---

### 3.3. Thiết kế Quỹ đạo Lặp Vết Mặt Đất (Repeating Ground Track - RGT)
Nhằm mục đích so sánh ảnh radar giao thoa (InSAR) hoặc theo dõi biến động định kỳ, quỹ đạo cần lặp lại vết mặt đất chính xác sau $D$ ngày và $R$ vòng quay:
$$R \cdot \omega_E' = D \cdot n'$$
Trong đó:
*   $\omega_E' = \omega_E - \dot{\Omega}$ là tốc độ tự quay biểu kiến của Trái Đất so với mặt phẳng quỹ đạo.
*   $n' = n + \dot{\omega}$ là tần số quay điểm cận địa (anomalistic mean motion).
*   $R, D$ là các số nguyên nguyên tố cùng nhau.

#### Bảng thiết kế quỹ đạo RGT mẫu cho giám sát Đông Nam Á:
*   *Độ cao thiết kế:* $h = 560\text{ km}$ ($a = 6938.137\text{ km}$)
*   *Độ nghiêng:* $i = 22.5^\circ$
*   *Chu kỳ lặp:* $D = 3\text{ ngày}$, $R = 46\text{ vòng}$
*   *Khoảng cách hai vệt kề tại xích đạo:* $\Delta L = \frac{2\pi R_{\oplus}}{R} \approx 871\text{ km}$ (hoàn toàn phủ kín bằng cảm biến SAR có dải quét $ScanSAR \approx 100 - 150\text{ km}$ kết hợp khả năng nghiêng góc $\pm 35^\circ$).

---

### 3.4. Cấu hình Chòm vệ tinh Walker (Walker Constellation)
Để đạt được thời gian tái quan sát dưới 1 giờ (Revisit time $< 60$ phút) phục vụ cảnh báo sớm hàng hải trên Biển Đông và khu vực eo biển:
*   **Ký hiệu Walker:** $i: T / P / F$
    *   $T$: Tổng số vệ tinh.
    *   $P$: Số mặt phẳng quỹ đạo phân bố đều quanh kinh độ điểm nút.
    *   $F$: Pha tương đối giữa các vệ tinh giữa các mặt phẳng lân cận ($0 \le F \le P - 1$).
*   **Cấu hình đề xuất cho khu vực:**
    *   **Walker Delta:** $24^\circ: 8 / 4 / 1$ tại độ cao $h = 550\text{ km}$.
    *   4 mặt phẳng quỹ đạo có $\Delta \Omega = 360^\circ / 4 = 90^\circ$.
    *   Mỗi mặt phẳng gồm 2 vệ tinh đối xứng nhau $180^\circ$.
    *   Đảm bảo thời gian giãn cách quan sát lớn nhất (maximum revisit gap) trên khu vực Biển Đông $< 75\text{ phút}$.

---

## 4. Các Dạng Quỹ Đạo LEO Đặc Biệt

### 4.1. Quỹ đạo Đóng Băng (Frozen Orbit)
Trong các nhiệm vụ đo cao độ chính xác (altimetry) hoặc trinh sát quang học cần độ cao không đổi ở từng vĩ độ, hiện tượng dịch chuyển điểm cận địa $\dot{\omega}$ và biến thiên độ lệch tâm $e$ là điều bất lợi.
Quỹ đạo đóng băng triệt tiêu biến thiên chu kỳ dài do tương tác giữa $J_2$ và thành phần sóng hài bậc lẻ $J_3$:
$$\frac{de}{dt} \approx -\frac{3}{2} \frac{J_3}{J_2} \left(\frac{R_{\oplus}}{a}\right) n \sin(i) \sin(\omega) = 0$$
$$\frac{d\omega}{dt} \approx \frac{3}{4} J_2 \left(\frac{R_{\oplus}}{a}\right)^2 n (5\cos^2(i) - 1) \left[ 1 + \frac{J_3}{2 J_2 e} \left(\frac{R_{\oplus}}{a}\right) \frac{\sin^2(i) - e^2 \cos^2(i)}{\sin(i)} \sin(\omega) \right] = 0$$

*   **Điều kiện quỹ đạo đóng băng:**
    1.  $\omega = 90^\circ$ (hoặc $270^\circ$).
    2.  Độ lệch tâm cân bằng:
        $$e_{frozen} \approx -\frac{J_3}{2 J_2} \left(\frac{R_{\oplus}}{a}\right) \sin(i)$$
    Với $J_3 \approx -2.53 \times 10^{-6}$ và $J_2 \approx 1.0826 \times 10^{-3}$, tại độ cao $700\text{ km}$ và $i = 98^\circ$, giá trị $e_{frozen} \approx 0.00115$. Điểm cận địa được "khóa" cố định ở cực Bắc hoặc cực Nam.

---

### 4.2. Quỹ đạo có Độ Nghiêng Tới Hạn (Critical Inclination)
Để triệt tiêu hoàn toàn tốc độ quay của điểm cận địa ($\dot{\omega} = 0$) mà không phụ thuộc vào độ lệch tâm:
$$5\cos^2(i) - 1 = 0 \implies \cos(i) = \pm \frac{1}{\sqrt{5}}$$
*   $i \approx 63.435^\circ$ (Quỹ đạo thuận chiều)
*   $i \approx 116.565^\circ$ (Quỹ đạo nghịch hành)
*   *Ứng dụng trong LEO:* Dùng cho các vệ tinh viễn thám hình elip (khi muốn duy trì điểm cận địa hay viễn địa cố định tại một vĩ độ cụ thể mà không tốn nhiên liệu hiệu chỉnh $\omega$).

---

### 4.3. Quỹ đạo LEO Siêu Thấp (Very Low Earth Orbit - VLEO)
*   **Độ cao:** $200\text{ km} - 350\text{ km}$.
*   **Ưu điểm:**
    *   Độ phân giải quang học mặt đất (GSD) được cải thiện theo tỷ lệ $\propto 1/h$. Kính quang học kích thước nhỏ hơn $50\%$ vẫn cho cùng độ phân giải so với vệ tinh ở $600\text{ km}$.
    *   Công suất phát của SAR giảm theo tỷ lệ $P_{tx} \propto h^3$ đến $h^4$, giảm triệt để khối lượng máy phát và tản nhiệt.
    *   Độ trễ truyền dẫn vô tuyến siêu nhỏ.
    *   Tự hủy an toàn: Lực cản khí quyển giúp vệ tinh tự tái hồi khí quyển trong vài tuần nếu mất kiểm soát, giải quyết vấn đề rác vũ trụ.
*   **Thách thức:** Cần hệ thống đẩy điện (Electric Propulsion - Hall Thruster/Gridded Ion) với khí nén hoặc sử dụng lực đẩy hút khí trực tiếp từ khí quyển ngoài (Air-Breathing Electric Propulsion - ABEP) để cân bằng lực cản liên tục.

---

## 5. Bảng Tổng Hợp Thông Số Thiết Kế Minh Họa

Bảng dưới đây trình bày các bộ thông số kỹ thuật quỹ đạo tiêu chuẩn được tối ưu hóa theo từng kịch bản nhiệm vụ:

| Thuộc tính quỹ đạo | Kịch bản 1: SSO Giám sát Quang học | Kịch bản 2: SSO Radar SAR (Dawn-Dusk) | Kịch bản 3: Tối ưu Đông Nam Á & Nam TQ | Kịch bản 4: VLEO Trinh sát Độ phân giải cao |
| :--- | :--- | :--- | :--- | :--- |
| **Loại quỹ đạo** | Sun-Synchronous (SSO) | Sun-Synchronous (Dawn-Dusk) | Low-Inclination (LIO / RGT) | Very Low Earth Orbit (VLEO) |
| **Độ cao trung bình ($h$)** | $500.0\text{ km}$ | $620.0\text{ km}$ | $540.0\text{ km}$ | $280.0\text{ km}$ |
| **Bán trục lớn ($a$)** | $6878.14\text{ km}$ | $6998.14\text{ km}$ | $6918.14\text{ km}$ | $6658.14\text{ km}$ |
| **Độ lệch tâm ($e$)** | $0.00115\text{ (Frozen)}$ | $0.0001\text{ (Near-circ)}$ | $0.0005$ | $0.0002$ |
| **Độ nghiêng ($i$)** | $97.40^\circ$ | $97.87^\circ$ | $23.50^\circ$ | $96.65^\circ\text{ (SSO)}$ |
| **Góc cận điểm ($\omega$)** | $90.0^\circ$ | Bất kỳ | $90.0^\circ$ | Bất kỳ |
| **Chu kỳ quỹ đạo ($T$)** | $94.62\text{ phút}$ | $97.10\text{ phút}$ | $95.44\text{ phút}$ | $90.12\text{ phút}$ |
| **Vận tốc quỹ đạo ($v$)** | $7.61\text{ km/s}$ | $7.55\text{ km/s}$ | $7.59\text{ km/s}$ | $7.74\text{ km/s}$ |
| **Giờ vượt nút (LTAN)** | 10:30 AM | 06:00 AM | Không cố định | 11:00 AM |
| **Độ lặp vết ($D$ / $R$)** | $14\text{ ngày} / 213\text{ vòng}$ | $11\text{ ngày} / 163\text{ vòng}$ | $3\text{ ngày} / 45\text{ vòng}$ | $2\text{ ngày} / 32\text{ vòng}$ |
| **Tần suất quét mục tiêu (ĐNA)**| 1 lần / ngày (cần roll) | 1 - 2 lần / ngày | 4 - 6 lần / ngày | 1 lần / ngày |
| **Tuổi thọ dự kiến (không đẩy)** | $\sim 5 - 8\text{ năm}$ | $> 15\text{ năm}$ | $\sim 7 - 10\text{ năm}$ | $< 6\text{ tháng}$ (cần thruster) |

---

## 6. Đề Xuất Kiến Trúc Chòm Vệ Tinh Lai (Hybrid Constellation)

Để đạt hiệu quả tối ưu cho nhiệm vụ bảo vệ chủ quyền biển đảo, quan sát tài nguyên và trinh sát thời gian thực khu vực Đông Nam Á & Biển Đông, kiến trúc khuyến nghị là **Hệ thống vệ tinh hỗn hợp**:

```
                       ┌──────────────────────────────────────────────┐
                       │   KIẾN TRÚC CHÒM VỆ TINH LEO LAI (HYBRID)   │
                       └──────────────────────┬───────────────────────┘
                                              │
                      ┌───────────────────────┴───────────────────────┐
                      ▼                                               ▼
         ┌─────────────────────────┐                     ┌─────────────────────────┐
         │     PHÂN LỚP QUAN SÁT   │                     │    PHÂN LỚP TẦN SUẤT    │
         │       TOÀN CẦU          │                     │    ĐÔNG NAM Á / NAM TQ  │
         ├─────────────────────────┤                     ├─────────────────────────┤
         │ • 2-4 Vệ tinh SSO       │                     │ • 4-8 Vệ tinh LIO       │
         │ • Độ cao: 550 - 620 km  │                     │ • Độ cao: 500 - 550 km  │
         │ • Độ nghiêng: ~97.8°    │                     │ • Độ nghiêng: 20° - 25° │
         │ • Nhiệm vụ: Lập bản đồ, │                     │ • Nhiệm vụ: Revisit cao │
         │   quang học phủ rộng    │                     │   (30-60p), AIS/SAR biển│
         └─────────────────────────┘                     └─────────────────────────┘
```

1.  **Phân lớp Toàn cầu (Global Coverage Layer):** Gồm 2 đến 4 vệ tinh SSO (quang học kết hợp SAR) bay ở độ cao $\sim 550\text{ km}$, cung cấp ảnh có độ chiếu sáng chuẩn hóa toàn cầu và bản đồ độ phân giải siêu cao.
2.  **Phân lớp Khu vực (Regional Low-Inclination Layer):** Gồm 4 đến 8 vệ tinh nhỏ/micro-satellites bay quỹ đạo nghiêng thấp $i = 20^\circ - 24^\circ$. Phân lớp này đóng vai trò then chốt trong việc giảm độ trễ trinh sát hàng hải, giám sát tàu bè qua lại eo biển và các thực thể đảo/đá trên Biển Đông với tần suất quét dày đặc dưới 1 giờ.
