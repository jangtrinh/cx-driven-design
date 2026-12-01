# Khung Phương pháp CX-to-UI 5 Tầng

[English](cx-to-ui-framework.md) | [Tiếng Việt](cx-to-ui-framework.vi.md)

Khung phương pháp CX-to-UI chuyển hóa sự bất định trong dịch vụ vật lý thành năm tầng kiến trúc có thứ tự. Mỗi tầng giải quyết một câu hỏi cốt lõi của khách hàng, đi kèm hợp đồng giao diện cụ thể và cổng kiểm chứng đạt/không đạt.

---

## Tổng quan Kiến trúc

| Tầng | Câu hỏi CX Cốt lõi | Bề mặt UI / Cơ chế | Cổng Kiểm chứng |
| --- | --- | --- | --- |
| **1. Kiểm toán Lo âu & Kỳ vọng** | Điều bất ngờ vật lý nào gây hối tiếc? | Danh mục rủi ro CX & phân loại phân khu | Đủ 20 điểm kiểm toán được ánh xạ vào state hoặc mốc bản đồ |
| **2. Bằng chứng Cảm quan & Thời gian** | Tôi sẽ thấy và nghe gì đúng giờ đó? | Living Horizon liên tục + chip âm thanh/tầm nhìn | Ảnh, bộ lọc ánh sáng, khung kính và nhãn dB đổi theo `time` & `zone` |
| **3. Thao tác Trực tiếp Trên Vật thể** | Tôi có thể kiểm tra và chỉnh không gian trực tiếp không? | Canvas isometric Hairline + Thanh Lệnh Đáy Duy Nhất | Không có thanh nút trên header; `topoSortSolids` 3D AABB chống cắt hình |
| **4. Ràng buộc Vật lý & Công thái học** | Mọi người trong nhóm có ngồi vừa không? | Bộ tính nhân trắc + cảnh báo ẩn khi sạch + nút sửa 1 chạm | Chỉ hiện cảnh báo khi `warn`/`bad`; không hiện nhãn thừa `"Comfortable"` |
| **5. Biên bản Bàn giao Vận hành** | Điểm dịch vụ có chuẩn bị đúng như vậy không? | Host / Ops Prep Brief có cấu trúc khi xác nhận | Xuất đúng kích thước bàn, số ghế, bàn ghép và vị trí sát lối đi |

---

## Tầng 1 — Kiểm toán Lo âu & Kỳ vọng (Anxiety & Expectation Audit)

**Mục đích:** Liệt kê mọi rủi ro vật lý khó đảo ngược trước khi chọn component hay viết CSS.

### Hợp đồng Thiết kế
1. **Kiểm tra tính khó đảo ngược:** Xác định các cam kết mà khách không thể dễ dàng đổi khi đã tới nơi (bàn tối kỷ niệm, ghế chuyến bay dài, phòng khách sạn nhiều đêm, vé xem biểu diễn, lộ trình tiếp cận phòng khám).
2. **Điểm mốc định hướng:** Đặt các mốc thực địa rõ ràng (`ENTRANCE`, `HOST`, `WC`, thang máy, cửa kiểm soát, sân khấu/vách kính) để mặt bằng không trôi lơ lửng trong khoảng trống.
3. **Phân loại khu vực thực chất:** Thay thế tên chung chung (`"Thường"`, `"VIP"`) bằng tên gắn đặc tính cảm quan thực (`Skyline Window`, `Garden Terrace`, `Main Dining`, `Wine Lounge`, `Chef's Counter`).

### Kiểm chứng
- Chạy [Danh mục Kiểm toán Lo âu CX 20 điểm](../skills/cx-driven-ui/references/cx-anxiety-checklist.md). Mọi ẩn số về lối đi, độ ồn, ánh sáng hoặc kích thước đều phải được xử lý trong state.

---

## Tầng 2 — Bằng chứng Cảm quan & Thời gian (Living Horizon)

**Mục đích:** Xóa bỏ khoảng cách giữa ảnh quảng cáo và góc nhìn thực tế tại khung giờ đã đặt.

### Hợp đồng Thiết kế
1. **Living Horizon thường trực:** Neo ảnh chụp thực tế ngay phía trên hoặc làm nền trực tiếp cho sân khấu không gian (`.horizon-layer`), thay vì giấu ảnh vào hộp thoại gallery tách rời.
2. **Ánh sáng gắn với giờ đặt:** Liên kết ảnh chân trời và bộ lọc sắc độ với giờ khách chọn (`08:30 Morning`, `12:30 Noon`, `17:30 Sunset`, `19:30 Twilight`, `21:00 Night`).
3. **Góc nhìn chuẩn theo phân khu:** Khi bàn/chỗ quay vào trong (`kitchen`, `main`, `lounge`, phòng khách sạn hướng sân trong, ghế giữa khoang bay), đổi ảnh sang góc nội thất thực và ẩn khung kính ngoại cảnh (`povMullionsEl.classList.toggle("hidden", zone !== "window")`).
4. **Chip thông số cảm quan:** Hiển thị thông số đo được (`Quiet · 50 dB` so với `Lively · 68 dB`, khung cảnh, ánh sáng) trong `.sensory-chips` ở chế độ xem toàn cảnh.

### Kiểm chứng
- Chuyển từ `W2` (`19:30 Twilight`) sang `W2` (`08:30 Morning`), rồi sang `K1` (`Chef's Counter`), rồi sang `L1` (`Wine Lounge`) phải cập nhật tức thì ảnh nền, khung kính, góc xoay (`panOffset`) và nhãn decibel mà không cần rời màn hình chính.

---

## Tầng 3 — Thao tác Trực tiếp Trên Vật thể & Thanh Lệnh Đáy Duy Nhất

**Mục đích:** Giữ ánh nhìn và con trỏ của người dùng trên vật thể thật, gom toàn bộ điều khiển chung về một thanh cố định duy nhất.

### Hợp đồng Thiết kế
1. **Một Thanh Lệnh Đáy Duy Nhất (`.bottom-dock`):** Đặt số khách, bộ chọn giờ, tóm tắt bàn, các tab chế độ (`Hall`, `Table Seats`, `Full View`) và nút `Reserve` vào một thanh đáy thống nhất. Các góc trên chỉ giữ nhận diện thương hiệu thụ động.
2. **Bắt điểm chạm trực tiếp trên canvas:** Người dùng bấm thẳng vào bàn trên mặt bằng isometric (`fpHost` qua `unproj(fpC, sx, sy, 10)`) và bấm thẳng vào người hoặc vòng tròn trống trên sàn quanh bàn (`arHost` qua `unproj(arCam, sx, sy, 14)`).
3. **Sắp xếp chiều sâu 3D AABB (`topoSortSolids`):** Mọi khối hình dựng nổi (`[x0, y0, z0, x1, y1, z1]`) phải được sắp xếp topo trước khi vẽ ra SVG DOM để vật thể gần không bao giờ bị cắt ngang bởi chân bàn, ghế băng hay mặt bàn ở xa hơn.
4. **Một font chữ thống nhất:** Dùng duy nhất một họ font cho cả HTML lẫn nhãn SVG (`--font: "Be Vietnam Pro", sans-serif` trong SORA Rooftop) để tránh đứt gãy thị giác giữa bản vẽ kỹ thuật và nút điều khiển.

### Kiểm chứng
- Kiểm tra trên desktop (`1280 × 800`) và di động (`390 × 844`): không tràn ngang, không chồng chéo nút ở phần đầu trang và không lỗi cắt lớp Z ở bàn tròn, bàn ghép, ghế băng hay xe lăn.

---

## Tầng 4 — Ràng buộc Vật lý & Công thái học

**Mục đích:** Thay thế phép đếm số ghế thô bằng tính toán va chạm theo centimet và nguyên tắc im lặng khi hợp lệ.

### Hợp đồng Thiết kế
1. **Mô hình hình học nội thất:** Mỗi vị trí lưu kích thước thật (`lengthCm`, `depthCm`, `baseSeats`, `maxChairs`, `mergeWith`, `boothSide`, `shape`).
2. **Mẫu thể trạng & tùy chỉnh:** Cung cấp mẫu nhanh (`Standard`, `Tall / Broad`, `Wheelchair`) kèm bảng mở rộng (`heightCm`, `weightKg`) để tính `widthCm`, `legroomCm` và `needsAisle`.
3. **Quy tắc va chạm xác định:**
   - Cạnh bàn chữ nhật: `(totalAvailable - totalNeeded) / items.length` kết hợp `slot.spanCm - metrics.widthCm`.
   - Chu vi bàn tròn: `(Math.PI * (dims.lengthCm + 44) - totalNeeded) / roundItems.length`.
   - Giới hạn ghế băng cố định: `boothClash = slot.isBooth && (slot.maxLegroomCm - metrics.legroomCm < 0)`.
4. **Kỷ luật im lặng khi đạt chuẩn:** Nhãn trạng thái (`#footer-badge`, `#bp-fit-pill`) phải giữ `hidden` khi `evalRes.overall === "good"`. Chỉ hiển thị khi có vấn đề (`"Snug fit"`, `"Tight fit"`, `"Booth clash"`, `"N Unseated"`). Tuyệt đối không hiển thị nhãn xanh `"Comfortable"`.
5. **Sửa lỗi một chạm:** Khi có xung đột, tính ngay giải pháp khả thi nhất (`getSmartFixAction()`: `"Add N chairs"`, `"Merge A + B"`, hoặc `"Move to open ends"`).

### Kiểm chứng
- Mở `?mode=arrange&preset=broad4`: ghế băng trên của `M1` (giới hạn `44 cm`) phải báo đỏ `Booth clash`, tô đỏ vị khách và băng ghế bị cấn, đồng thời hiện nút `Move to open ends`. Bấm nút này phải chuyển hai khách cao/rộng ra hai đầu `L1`/`R1` và ẩn hoàn toàn nhãn cảnh báo.

---

## Tầng 5 — Biên bản Bàn giao Vận hành

**Mục đích:** Đảm bảo đội ngũ phục vụ tại điểm đến thiết lập chính xác cấu hình khách đã kiểm tra.

### Hợp đồng Thiết kế
1. **Tóm tắt chuẩn bị có cấu trúc:** Khi mở hộp thoại xác nhận, biên dịch kích thước bàn, số ghế (`activeChairCount`), mã bàn ghép, phân khu âm thanh, biên độ trống nhỏ nhất và nhu cầu đầu bàn/xe lăn thành văn bản bàn giao rõ ràng (`hostSpecEl`).
2. **Không suy đoán từ ghi chú tự do:** Nhân viên tiếp đón đọc được thông số thao tác ngay lập tức (`"Arrange 4 chairs (150×85 cm). Guest 1 (Wide clearance: 79cm / 58cm legroom)"`).

### Kiểm chứng
- Kiểm tra hộp thoại xác nhận với 3 kịch bản (bàn cửa sổ 2 khách, nhóm 7 khách ghép bàn, và `broad4` sau khi dời ra đầu bàn) để đảm bảo Host Prep Brief khớp hoàn toàn với state hiện tại.
