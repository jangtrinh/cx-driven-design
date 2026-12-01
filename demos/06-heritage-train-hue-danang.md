# Community Case 06: Hue–Da Nang Heritage Train (Tùng Đường)

[README](../README.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Workflow](../workflows/cx-discovery-to-prototype.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/) | [Watch Demo Reel](https://www.facebook.com/reel/1417221887150284)

**Author:** Tùng Đường (Community Prototype)  
**Inspiration:** Jang Trinh's theater-seat CX teardown & 5-Layer [CX-to-UI Framework](../framework/cx-to-ui-framework.md)  
**Video Walkthrough:** [Facebook Demo Reel](https://www.facebook.com/reel/1417221887150284)

This community case study documents Tùng Đường's interactive booking prototype for Vietnam's **Hue–Da Nang Heritage Train** (*Tàu Di sản Huế – Đà Nẵng*), born directly from real passenger frustration when standard rail ticketing maps obscure seat orientation, travel direction, and coastal scenery.

---

## Context & Origin

After reading Jang Trinh's teardown of why flat theater seat charts fail buyers, Tùng Đường applied the same CX-first lens to his own painful ticket-booking experience on the Hue–Da Nang Heritage Train (`HĐ1`–`HĐ4` along the Hai Van Pass).

Because the scenic coastline between Hue and Da Nang is the core reason travelers choose this heritage route over faster highway transit, choosing the wrong seat turns a three-hour panoramic rail journey into three hours of motion discomfort or facing inland rock walls.

---

## Why Existing Rail Seat Maps Fail CX

On the Hue–Da Nang Heritage Train, seats are **fixed in place** and arranged in **two opposing halves per carriage**. Depending on which direction the train is running (`Hue -> Da Nang` or `Da Nang -> Hue`), nearly half the seats in every carriage ride **backward**.

Standard railway booking interfaces render only abstract seat numbers on a symmetric grid, hiding three critical physical truths:
- **No carriage travel direction:** Passengers cannot tell which end of the carriage leads toward the locomotive.
- **No seat facing orientation:** Identical seat boxes give zero clue whether a seat faces forward or backward relative to motion.
- **No geographic side labels:** Passengers do not know which side of the aisle faces the **Sea side** (Lang Co Bay, Hai Van coastline) versus the **Mountain side**.

Even diligent travelers who read online reviews beforehand still miscalculate carriage numbering and accidentally book reverse-facing seats—discovering the mistake only after boarding when swaps are impossible on a sold-out train.

---

## Four CX-Driven UI Fixes in the Prototype

Tùng Đường's prototype replaces numeric guesswork with four deterministic visual and spatial interventions:

1. **Live Travel-Direction Arrow & Per-Seat Orientation Glyph**
   - A directional arrow along the carriage schematic explicitly shows which way the train travels for the selected route (`Hue -> Da Nang` vs. `Da Nang -> Hue`).
   - Every seat renders an unmistakable forward or reverse orientation glyph derived from the train's travel vector rather than static seat numbers.

2. **Explicit Geographic Side Labels (`Sea Side` vs. `Mountain Side`)**
   - Instead of abstract "Left / Right" or window codes, the carriage map stamps **Sea side** and **Mountain side** directly along the outer rails, dynamically flipping with route direction so scenic preference is verified in one glance.

3. **Instant Reverse-Seat Warning + 1-Tap Forward Switch**
   - Clicking any backward-facing seat triggers an immediate inline warning explaining that the seat rides facing opposite the train's travel direction.
   - Alongside the warning, a **1-tap switch** action jumps the passenger directly to an equivalent available forward-facing seat (preserving window/side preference where available).

4. **"Ngồi thử" (Try Sitting) 3D Carriage Preview**
   - Rather than relying on abstract 2D icons alone, selecting **"Ngồi thử"** flies the 3D camera directly into the chosen seat at passenger eye level.
   - Users can drag to look around the carriage interior, window alignment, and direction of travel—making backward orientation viscerally obvious before checkout.

---

## 5-Layer CX-to-UI Framework Mapping

| Framework Layer | Hue–Da Nang Heritage Train Implementation |
| --- | --- |
| **1. Anxiety & Expectation Audit** | Irreversible 3-hour scenic rail leg; fixed opposing seat banks cause ~50% reverse-facing risk; passengers fear motion sickness and missing the Hai Van coastal view despite reading reviews. |
| **2. Sensory & Temporal Proof** | Route-calibrated carriage direction arrow, **Sea side** vs. **Mountain side** geographic rails, and interactive **"Ngồi thử"** 3D eye-level carriage preview with 360-degree look-around. |
| **3. Direct On-Object Manipulation** | Interactive carriage seat map with per-seat forward/reverse glyphs, direct seat click inspection, and in-context camera flight into the selected seat. |
| **4. Physical & Ergonomic Constraints** | Evaluates seat facing vector against route direction (`dot(seatFacing, trainDirection) < 0`); stays silent on clean forward seats, warns immediately on reverse seats, and offers a **1-tap switch** to an equivalent forward-facing seat. |
| **5. Operations Handoff Brief** | Confirmed booking locks explicit carriage ID, seat number, forward/reverse orientation, and Sea/Mountain side allocation—eliminating post-boarding seat-swap disputes with train attendants. |

---

## Tóm tắt Tiếng Việt — Case Tàu Di sản Huế – Đà Nẵng (Tùng Đường)

**Bối cảnh:**  
Đây là prototype cộng đồng do **Tùng Đường** thực hiện, lấy cảm hứng từ bài phân tích UX chọn ghế rạp hát của Jang Trinh và xuất phát trực tiếp từ trải nghiệm ức chế của chính tác giả khi tự đặt vé **Tàu Di sản Huế – Đà Nẵng**.

**Lỗi CX cốt lõi của giao diện đặt vé hiện tại:**  
Toa tàu sử dụng ghế cố định chia làm hai nửa quay ngược chiều nhau. Tùy vào chiều tàu chạy (Huế vào Đà Nẵng hay Đà Nẵng ra Huế), gần một nửa số ghế trên mỗi toa sẽ bị **ngồi ngược chiều tàu chạy**. Trong khi đó, sơ đồ đặt vé thông thường chỉ hiện số ghế khô khan, hoàn toàn thiếu hướng tàu chạy, chiều quay của ghế và đâu là bên Biển hay bên Núi. Kết quả là ngay cả những hành khách đã cẩn thận đọc review trước vẫn rất dễ đặt nhầm ghế ngược chiều.

**4 giải pháp CX-Driven UI trong prototype của Tùng Đường:**
1. **Mũi tên hướng tàu chạy + ký hiệu chiều ghế:** Hiển thị rõ mũi tên hướng di chuyển của đoàn tàu trên sơ đồ toa kèm biểu tượng xuôi/ngược ngay trên từng ghế.
2. **Nhãn địa lý bên Biển / bên Núi trực tiếp trên sơ đồ:** Ghi thẳng **Bên Biển** và **Bên Núi** dọc hai mạn toa theo đúng chiều tuyến chạy, không bắt khách tự suy luận trái/phải.
3. **Cảnh báo tức thì + nút đổi 1 chạm khi chọn nhầm ghế ngược:** Khi bấm vào ghế quay ngược chiều tàu, giao diện cảnh báo ngay lập tức và cung cấp nút **đổi nhanh 1 chạm** sang ghế tương đương quay xuôi chiều.
4. **Chế độ "Ngồi thử" 3D trong toa tàu:** Camera bay thẳng vào đúng vị trí ghế vừa chọn ở tầm mắt hành khách, cho phép kéo chuột xoay nhìn xung quanh để cảm nhận trực quan cảm giác ngồi xuôi hay ngồi ngược trước khi thanh toán.

Xem video demo trực tiếp tại: [Facebook Reel — Tùng Đường](https://www.facebook.com/reel/1417221887150284).

---

**Demos:** [01 SORA Rooftop](01-fnb-sora-rooftop.md) · [02 Hotel](02-hotel-room-preview.md) · [03 Aviation](03-aviation-seat-experience.md) · [04 Healthcare](04-healthcare-clinic-journey.md) · [05 Theater](05-theater-and-events.md) · [06 Heritage Train](06-heritage-train-hue-danang.md)
