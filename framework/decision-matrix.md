# Decision Matrix: Spatial/Sensory UI vs. Standard Form Booking

[English](#english-matrix) | [Tiếng Việt](#ma-trận-quyết-định-tiếng-việt)

**Navigation:** [5-Layer Framework (EN)](cx-to-ui-framework.md) · [Tiếng Việt](cx-to-ui-framework.vi.md) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/) · [README](../README.md)

---

## English Matrix

Not every transaction warrants an isometric Hairline stage or a Living Horizon preview. Over-engineering a commodity appointment wastes engineering budget and slows repeat tasks. Use this four-factor scoring matrix to determine which architectural tier a booking or spatial flow requires.

### 1. Four Scoring Criteria (0–2 Points Each)

| Criterion | 0 — Low | 1 — Moderate | 2 — High |
| --- | --- | --- | --- |
| **Irreversibility** | Instant free swap on arrival (e.g., open coworking hotdesk) | Reassignable with effort or wait time (e.g., standard salon chair) | Locked once booked or seated (e.g., 12h flight seat, celebratory rooftop table, non-refundable theater ticket) |
| **Sensory Sensitivity** | Homogeneous environment (e.g., identical dental bays) | Noticeable variance between zones (e.g., quiet lounge vs. street-facing cafe) | Outcome depends heavily on light, noise dB, glare, or sightlines (e.g., sunset dining, hotel room, concert hall) |
| **Group Variance** | Solo booking or uniform party behavior | Fixed pairs with minor adjacency preferences | Mixed heights, ages, mobility aids, or split seating trade-offs (e.g., `4`–`10` dining guests, accessible companion seating) |
| **Physical Fit Risk** | Standardized clearance fits 99% of bodies | Occasional clearance friction (e.g., compact desk chair) | Hard physical limits cause pain or exclusion (e.g., `44 cm` banquette knee clash, `29"` aircraft pitch, wheelchair turning radius) |

### 2. Recommended Architecture by Total Score (0–8)

| Score | Recommended Tier | Required Layers | Concrete Example |
| --- | --- | --- | --- |
| **0–2** | **Plain Form + Time Slot Picker** | Minimal text inputs + clear confirmation | Haircut slot, quick parcel drop-off, generic car wash |
| **3–4** | **Zone-Aware Form + Sensory Tags** | Layer 1 + Layer 2 chips (`dB`, light, distance to exit/WC) | Coworking quiet-zone desk, standard outpatient clinic intake |
| **5–6** | **2D/Isometric Map + Horizon Preview** | Layers 1, 2, 3, and 5 (Living Horizon + Command Dock + Ops Brief) | Boutique hotel room selector, theater sightline seat map |
| **7–8** | **Full 5-Layer Spatial & Ergonomic Studio** | All 5 Layers including anthropometric collision checks | SORA Rooftop ([docs/index.html](../docs/index.html) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/)), long-haul aircraft cabin, accessible venue seating |

### 3. Anti-Overengineering Rule

Never add a 3D/isometric canvas if all units are physically interchangeable at check-in. Conversely, never ship a plain dropdown when two units with the same price carry materially different noise levels (`50 dB` vs. `68 dB`), sightlines, or physical clearance limits.

---

## Ma trận Quyết định (Tiếng Việt)

Không phải giao dịch nào cũng cần sân khấu isometric Hairline hay khung nhìn Living Horizon. Áp dụng phức tạp hóa cho lịch hẹn phổ thông sẽ gây lãng phí kỹ thuật và làm chậm thao tác lặp lại. Hãy chấm điểm theo bốn tiêu chí dưới đây để chọn đúng tầng kiến trúc giao diện.

### 1. Bốn Tiêu chí Chấm điểm (0–2 Điểm mỗi Tiêu chí)

| Tiêu chí | 0 — Thấp | 1 — Trung bình | 2 — Cao |
| --- | --- | --- | --- |
| **Tính Khó đảo ngược** | Đổi chỗ miễn phí tức thì khi tới (ví dụ bàn tự chọn coworking) | Đổi được nhưng tốn công hoặc phải chờ | Đã chốt là gần như khóa cứng (ghế bay 12 tiếng, bàn kỷ niệm tầng thượng, vé rạp không hoàn) |
| **Độ Nhạy Cảm quan** | Không gian đồng nhất (các buồng khám giống hệt nhau) | Có khác biệt vừa phải giữa các khu | Trải nghiệm phụ thuộc mạnh vào nắng, độ ồn dB, chói kính hoặc góc khuất sân khấu |
| **Biến thiên Nhóm** | Đi một mình hoặc đồng nhất | Đi theo cặp có nhu cầu ngồi cạnh nhau | Nhiều vóc dáng, độ tuổi, thiết bị hỗ trợ di chuyển hoặc tách/ghép bàn |
| **Rủi ro Vừa vặn Vật lý** | Kích thước chuẩn vừa cho 99% người dùng | Đôi khi hơi chật nhẹ | Giới hạn cứng gây đau hoặc không thể ngồi (ghế băng `44 cm`, khoảng gối máy bay, bán kính quay xe lăn) |

### 2. Kiến trúc Khuyến nghị theo Tổng điểm (0–8)

| Tổng điểm | Cấp độ Kiến trúc | Tầng Bắt buộc | Ví dụ Thực tế |
| --- | --- | --- | --- |
| **0–2** | **Biểu mẫu Phẳng + Chọn Giờ** | Nhập liệu gọn + xác nhận rõ ràng | Đặt lịch cắt tóc, gửi bưu kiện, rửa xe |
| **3–4** | **Biểu mẫu theo Khu vực + Thẻ Cảm quan** | Tầng 1 + Tầng 2 (nhãn `dB`, ánh sáng, khoảng cách tới WC/lối ra) | Bàn khu yên tĩnh coworking, tiếp nhận phòng khám ngoại trú thường |
| **5–6** | **Bản đồ Isometric + Khung nhìn Thực tế** | Tầng 1, 2, 3 và 5 (Living Horizon + Bottom Dock + Ops Brief) | Chọn phòng khách sạn, chọn ghế rạp hát theo nón tầm nhìn |
| **7–8** | **Studio Không gian & Công thái học Đủ 5 Tầng** | Toàn bộ 5 Tầng kèm kiểm tra va chạm nhân trắc học | SORA Rooftop ([docs/index.html](../docs/index.html) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/)), ghế máy bay đường dài, chỗ ngồi tiếp cận sự kiện |

### 3. Quy tắc Chống Phức tạp hóa Thừa

Không dựng canvas isometric nếu mọi vị trí đều giống nhau hoàn toàn khi nhận chỗ. Ngược lại, tuyệt đối không dùng menu thả xuống đơn giản khi hai vị trí cùng giá tiền nhưng chênh lệch rõ rệt về độ ồn (`50 dB` vs. `68 dB`), tầm nhìn bị che hoặc giới hạn khoảng để chân.
