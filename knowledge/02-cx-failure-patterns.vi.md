# Sáu Phản mẫu Thất bại CX trong UI Đặt chỗ & Không gian (và Cách Khắc phục)

[English](02-cx-failure-patterns.md) | [Tiếng Việt](02-cx-failure-patterns.vi.md)

**Điều hướng:** [Vì sao CX Dẫn dắt UI/UX](01-why-cx-drives-uiux.vi.md) · [Khung Phương pháp 5 Tầng](../framework/cx-to-ui-framework.vi.md) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/) · [README](../README.vi.md)

Qua các ngành dịch vụ ăn uống, khách sạn, hàng không, y tế và sự kiện trực tiếp, sự cố trải nghiệm trên giao diện thường bắt nguồn từ sáu phản mẫu kiến trúc lặp đi lặp lại. Mỗi phản mẫu đều đẩy rủi ro bất định vật lý về phía khách hàng trong khi bề mặt giao diện trông vẫn gọn gàng.

---

## Phản mẫu 1: Định danh Trừu tượng (Abstract Identifiers)

**Biểu hiện:** Người dùng phải chọn từ các mã vô hồn (`"Bàn 12"`, `"Phòng 408"`, `"Ghế 23B"`, `"Khu C"`) trong menu thả xuống hoặc lưới hình chữ nhật 2D phẳng lì không có điểm mốc định hướng.

**Vì sao phá vỡ CX:** Mã bàn không mang ký ức không gian hay tương quan vật lý. Khách chọn `K1` hay `W2` không thể biết `K1` quay mặt vào bếp mở còn `W2` sát vách kính, hay `L2` cách lối vào và khu vệ sinh (`WC`) bao xa.

**Cách khắc phục xác định:**
- Dựng sơ đồ không gian đúng tỷ lệ kiến trúc, neo vào các mốc thực địa: lối vào (`ENTRANCE`), quầy lễ tân (`HOST`), nhà vệ sinh (`WC`), vách kính, bồn cây và khe lối đi.
- Trong [SORA Rooftop](../docs/index.html), cả 19 bàn đặt tại tọa độ thế giới thực (`wx`, `wy`) trên mặt bằng isometric Hairline (`fpSvg`, `viewBox="0 0 760 360"`), kèm mũi tên `ENTRANCE`, quầy `HOST`, hốc `WC` Tây-Nam và đường phân khu.

---

## Phản mẫu 2: Mù Thời gian Tĩnh (Static Time Blindness)

**Biểu hiện:** Trang đặt chỗ luôn hiển thị một bức ảnh cố định (thường là hoàng hôn hoặc trưa nắng đẹp) bất kể người dùng chọn khung giờ `08:30`, `12:30`, `17:30`, `19:30` hay `21:00`.

**Vì sao phá vỡ CX:** Góc nắng, độ chói kính, ánh sáng nội thất và bầu không khí thay đổi hoàn toàn theo giờ. Với phòng khách sạn hướng Tây hoặc ghế máy bay gần cửa sổ, giờ khởi hành quyết định việc khách được ngắm đường chân trời hay bị nắng chói mắt hoặc chỉ thấy kính đen phản chiếu.

**Cách khắc phục xác định:**
- Gắn trực tiếp lớp chân trời thị giác vào biến trạng thái `time` và `zone` đang chọn.
- Trong SORA Rooftop, **Living Horizon** (`#horizon-layer`) nạp ảnh đường chân trời tương ứng 5 khung giờ (`skyline-morning.jpg`, `skyline-noon.jpg`, `skyline-sunset.jpg`, `skyline-twilight.jpg`, `skyline-night.jpg`) và tự động chuyển sang ảnh nội thất (`kitchen-pass.jpg`, `interior-main-dining.jpg`, `interior-lounge.jpg`) kèm bộ lọc ánh sáng theo giờ khi chọn bàn bên trong.

---

## Phản mẫu 3: Công thái học Cào bằng (One-Size-Fits-All Ergonomics)

**Biểu hiện:** Hệ thống chỉ kiểm tra số nguyên (`guestsCount <= seats`) mà bỏ qua chiều cao, bề ngang vai, độ dài chân hoặc thiết bị hỗ trợ di chuyển.

**Vì sao phá vỡ CX:** Bốn người lớn không chiếm cùng một thể tích vật lý. Một vị khách `192 cm / 118 kg` ngồi vào ghế băng cố định sâu `44 cm` (`boothSide: "top"`) sẽ bị cấn đầu gối ngay lập tức, trong khi 4 khách `170 cm / 68 kg` ngồi rất thoải mái. Trên máy bay, khoảng cách ghế `29"` tạo ra trải nghiệm khác hẳn giữa hành khách `190 cm` và `165 cm`.

**Cách khắc phục xác định:**
- Tham số hóa kích thước nội thất (`lengthCm`, `depthCm`, `maxLegroomCm`, `isBooth`) song song với nhân trắc từng khách (`Standard`, `Tall / Broad`, `Wheelchair` hoặc tùy chỉnh `heightCm` / `weightKg`).
- Tính biên độ trống theo thời gian thực (`widthMargin`, `legroomMargin`, `boothClash`) và cung cấp nút sửa tự động một chạm (`smartFixBtn`: `"Move to open ends"`, `"Add N chairs"`, hoặc `"Merge M1 + M2"`).
- Quan trọng: **chỉ hiển thị cảnh báo khi có vấn đề** (`footerBadgeEl.hidden = evalRes.overall === "good"`), tuyệt đối không hiển thị nhãn thừa kiểu `"Comfortable"`.

---

## Phản mẫu 4: Thanh Công cụ Phân tán (Scattered Action Chrome)

**Biểu hiện:** Điều khiển bị xé lẻ lên thanh header trên cùng (ngày/số khách), cột lọc bên trái (khu vực), dải tab ở giữa, nút zoom bản đồ trôi nổi và thanh thanh toán riêng ở đáy.

**Vì sao phá vỡ CX:** Sự phân mảnh buộc mắt người dùng đảo lên xuống liên tục giữa cụm nút bấm và sân khấu không gian, đồng thời bóp nghẹt diện tích hiển thị trên laptop (`1280 × 800`) và điện thoại.

**Cách khắc phục xác định:**
- Giữ các góc trên cùng ở trạng thái tĩnh (chỉ hiển thị tên địa điểm và tóm tắt ngày/giờ).
- Gom toàn bộ thao tác quyết định chính (`guests`, `time`, tên bàn đang chọn, chuyển chế độ `Hall / Table Seats / Full View` và nút `Reserve`) vào **một Thanh Lệnh Đáy Duy Nhất** (`.bottom-dock`).
- Đặt các bảng phụ theo ngữ cảnh (như khay chọn giờ `time-tray` hoặc popover công thái học `seat-popover`) neo ngay tại nút hoặc đối tượng kích hoạt chúng.

---

## Phản mẫu 5: Ràng buộc Chưa Kiểm chứng (Lỗi Chiều sâu & Sức chứa Ảo)

**Biểu hiện:** Sơ đồ tùy biến gặp lỗi vẽ đè chiều sâu (mặt bàn bị chân bàn đè lên, ghế xuyên qua tường, bàn tròn cắt ngang người ngồi) hoặc cho phép đặt cấu hình bất khả thi (ví dụ 7 khách ngồi bàn 5 ghế mà không ghép).

**Vì sao phá vỡ CX:** Lỗi cắt hình Z-clipping phá hủy niềm tin không gian: nếu bản vẽ còn dựng sai vị trí ghế và bàn, khách sẽ không tin vào độ chính xác của mặt bằng. Cho phép đặt quá tải tạo ra sự cố chắc chắn khi nhận chỗ.

**Cách khắc phục xác định:**
- Áp dụng sắp xếp topo theo hộp giới hạn 3D (`topoSortSolids`) cho mọi khối hình (`chân bàn`, `mặt bàn`, `ghế băng`, `chậu cây`, `ghế`, `thân người`, `đầu`, `bánh xe lăn`) để vật thể gần luôn che khuất đúng vật thể xa.
- Khóa các trạng thái bất khả thi ngay từ tầng dữ liệu (`getFitCategory`: `standard`, `expand`, `merge`, `reserved`, `toosmall`) và tự động hiệu chỉnh khi đổi số khách (`ensureValidSelection`).

---

## Phản mẫu 6: Đứt gãy Ngữ cảnh Vận hành (Lost Operations Context)

**Biểu hiện:** Màn hình xác nhận chỉ ghi `"Đặt bàn thành công cho 4 khách lúc 19:30"`, làm rơi mất toàn bộ thông tin vừa cấu hình như thêm mấy ghế, ghép bàn nào hay ai cần ngồi đầu bàn sát lối đi.

**Vì sao phá vỡ CX:** Sự chính xác ở bước đặt chỗ trở nên vô nghĩa nếu lễ tân, buồng phòng, tiếp viên hàng không hoặc bộ phận tiếp nhận phòng khám không nhận được hướng dẫn chuẩn bị cụ thể.

**Cách khắc phục xác định:**
- Biên dịch mọi trạng thái không gian và nhân trắc thành **Biên bản Bàn giao Vận hành (Operations Handoff Brief)** ngay trong dữ liệu xác nhận.
- Trong SORA Rooftop, `hostSpecEl` xuất ra chỉ dẫn phần cứng và vị trí rõ ràng: ví dụ `Host Prep Brief: Arrange 4 chairs (150×85 cm). Guest 1 (Wide clearance: 79cm / 58cm legroom); Guest 3 (Wide clearance: 73cm / 55cm legroom).`

---

**Tiếp theo:** [Khung Phương pháp 5 Tầng](../framework/cx-to-ui-framework.vi.md) · [Ma trận Quyết định](../framework/decision-matrix.md) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/) · [English](02-cx-failure-patterns.md)
