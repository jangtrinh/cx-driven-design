# Quy trình 6 Pha: Từ Khám phá CX đến Prototype Kiểm chứng

[English](cx-discovery-to-prototype.md) | [Tiếng Việt](cx-discovery-to-prototype.vi.md)

**Điều hướng:** [README](../README.vi.md) · [Khung Phương pháp 5 Tầng](../framework/cx-to-ui-framework.vi.md) · [Ma trận Quyết định](../framework/decision-matrix.md) · [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

Quy trình này ghi lại chính xác lộ trình kỹ thuật đã chuyển hóa bài toán đặt bàn trừu tượng ban đầu (phân tích Inspora) qua năm vòng lặp (`v1` đến `v5`) thành [prototype tham chiếu SORA Rooftop](../docs/index.html).

---

## Pha 1 — Giải phẫu Ma sát Vật lý Thực tế

**Đầu vào:** Nghiên cứu thực địa, ràng buộc mặt bằng và phàn nàn của khách.  
**Đầu ra:** Bản đồ lo âu xếp hạng theo mức độ và danh mục phân khu.

1. Kiểm toán những gì hỏng hóc ngoài đời thực thay vì sao chép giao diện đối thủ.
2. Trong quá trình phân tích từ Inspora sang SORA, bốn ma sát cốt lõi lộ diện:
   - Khách đặt `"Rooftop"` không biết bàn mình hướng ra sông East River, quay vào sảnh chính hay ngồi sát bếp mở.
   - Khách không định vị được bàn so với lối vào (`ENTRANCE`), quầy đón (`HOST`) hay nhà vệ sinh (`WC`).
   - Nhóm `4`–`7` người thường gặp chật chội khi chiều sâu ghế băng cố định (`44 cm`) đụng khách cao lớn hoặc bàn nhỏ chưa ghép.
   - Lễ tân thiếu thông số chuẩn bị có cấu trúc trước giờ đón khách.

---

## Pha 2 — Mô hình hóa Thực tế Cảm quan & Thời gian

**Đầu vào:** Danh mục phân khu + lịch phục vụ trong ngày.  
**Đầu ra:** Ma trận ảnh Living Horizon và siêu dữ liệu âm thanh/tầm nhìn.

1. Loại bỏ băng chuyền ảnh marketing tách rời. Neo một lớp chân trời sống (`.horizon-layer`) thường trực ngay phía trên mặt bằng.
2. Gắn năm khung giờ ngoại cảnh (`08:30`, `12:30`, `17:30`, `19:30`, `21:00`) với năm ảnh đường chân trời đúng ánh sáng ([skyline-morning.jpg](../docs/assets/skyline-morning.jpg) đến [skyline-night.jpg](../docs/assets/skyline-night.jpg)).
3. Gắn các phân khu hướng nội thất với góc nhìn thật ([kitchen-pass.jpg](../docs/assets/kitchen-pass.jpg), [interior-main-dining.jpg](../docs/assets/interior-main-dining.jpg), [interior-lounge.jpg](../docs/assets/interior-lounge.jpg)) và ẩn khung kính ngoại cảnh khi khu vực không nhìn ra ngoài.
4. Gắn nhãn độ ồn đo được (`Quiet · 50 dB` đến `Lively · 68 dB`) cho từng phân khu.

---

## Pha 3 — Gom về Một Thanh Lệnh Đáy Duy Nhất

**Đầu vào:** Tham số đặt chỗ toàn cục (`guests`, `time`, `mode`, `reserve`) và thao tác trên từng bàn.  
**Đầu ra:** Bố cục Bottom Command Dock thống nhất (tinh chỉnh `v2` -> `v3`).

1. Ở các bản đầu (`v1`/`v2`), bộ chọn ngày, số khách, lọc khu vực và chuyển chế độ nằm rải rác trên thanh trên cùng và cột bên—làm chật màn hình `1280 × 800` và xé lẻ tầm mắt.
2. Từ `v3`, giữ các góc trên chỉ làm nhiệm vụ nhận diện thụ động (`brand-mark`) và gom toàn bộ `guests-dec/inc`, `time-trigger-btn`, `footer-title`, `footer-badge`, `mode-tabs` (`Hall`, `Table Seats`, `Full View`) và `reserve-btn` vào một `.bottom-dock` duy nhất.
3. Thống nhất **một họ font chữ duy nhất** cho cả HTML và SVG (`"Be Vietnam Pro", sans-serif`) và ẩn hoàn toàn nhãn trạng thái khi `evalRes.overall === "good"`.

---

## Pha 4 — Ép Chuẩn Hình học & Thứ tự Chiều sâu Z

**Đầu vào:** Kích thước nội thất thật (`lengthCm`, `depthCm`, `boothSide`, `shape`) và quy tắc nhân trắc học.  
**Đầu ra:** Hai engine Hairline isometric dùng sắp xếp topo 3D AABB (`v4` -> `v5`).

1. Xây dựng Chế độ 1 (`fpSvg`: 19 bàn trong 5 khu + `ENTRANCE` + `HOST` + `WC`) và Chế độ 2 (`arSvg`: bàn, ghế, ghế băng, nến, khách ngồi, bánh xe lăn và vòng tròn vị trí trống tương tác trực tiếp).
2. Trong lần kiểm chứng hình ảnh `v4`, phép sắp xếp gần đúng theo tâm đã gây lỗi cắt hình ở bàn tròn (`W4`, `M5`, `L1`), lưng ghế băng và ghế kề nhau.
3. Triển khai `topoSortSolids(items)` ở `v5` bằng hộp giới hạn 3D (`[x0, y0, z0, x1, y1, z1]`) có xử lý riêng `roundTop` và phá vỡ đồng hạng xác định, triệt tiêu toàn bộ lỗi Z-clipping.
4. Nối sự kiện chạm trực tiếp qua `unproj(...)` và gắn hàm kiểm tra công thái (`evaluateFit()`) với nút sửa một chạm (`getSmartFixAction()`).

---

## Pha 5 — Chụp Bằng chứng Hình ảnh Thực tế

**Đầu vào:** Bản chạy cục bộ của [docs/index.html](../docs/index.html) ([Live Demo](https://jangtrinh.github.io/cx-driven-design/)).  
**Đầu ra:** Bộ ảnh chụp kiểm chứng các trạng thái trọng yếu ([preview-hall.png](../docs/assets/preview-hall.png), [preview-seats-clash.png](../docs/assets/preview-seats-clash.png), [preview-seats-round.png](../docs/assets/preview-seats-round.png), [preview-lounge.png](../docs/assets/preview-lounge.png)).

1. Không bao giờ chỉ dựa vào đọc mã nguồn. Render trang thật trên trình duyệt qua từng kịch bản chính:
   - [preview-hall.png](../docs/assets/preview-hall.png): Chế độ `Hall` mặc định với 19 bàn, mốc `ENTRANCE`/`WC`, Living Horizon và thanh đáy sạch không nhãn thừa.
   - [preview-seats-clash.png](../docs/assets/preview-seats-clash.png): `?mode=arrange&preset=broad4` chứng minh phát hiện đỏ `Booth clash` tại `M1` và nút sửa `Move to open ends`.
   - [preview-seats-round.png](../docs/assets/preview-seats-round.png): Bàn tròn `W4` chứng minh thứ tự lớp Z sạch sẽ (`topoSortSolids`) và không hiện nhãn thừa khi đạt chuẩn.
   - [preview-lounge.png](../docs/assets/preview-lounge.png): `?table=L1&mode=preview` chứng minh đổi góc nhìn nội thất ([interior-lounge.jpg](../docs/assets/interior-lounge.jpg)), chip `52 dB` và mini-HUD.
2. Kiểm tra hiển thị di động (`390 × 844`), không có lỗi console và kiểm tra `Host Prep Brief` trong `confirm-dialog`.

---

## Pha 6 — Đóng gói & Xuất bản

**Đầu vào:** [docs/index.html](../docs/index.html), [docs/framework.html](../docs/framework.html), tài nguyên ảnh/kernel ([docs/assets/hairline-kernel.js](../docs/assets/hairline-kernel.js), [preview-hall.png](../docs/assets/preview-hall.png)) và [Khung Phương pháp 5 Tầng](../framework/cx-to-ui-framework.vi.md).  
**Đầu ra:** Bản triển khai tĩnh ([docs/index.html](../docs/index.html)) và bộ skill di động [cx-driven-ui](../skills/cx-driven-ui/SKILL.md).

1. Giữ `docs/` chạy tĩnh không phụ thuộc bundler (`.nojekyll`, đường dẫn tương đối `assets/*`) để GitHub Pages hiển thị giống hệt máy cục bộ.
2. Đóng gói các quy tắc kỹ thuật tái sử dụng vào [skills/cx-driven-ui/SKILL.md](../skills/cx-driven-ui/SKILL.md) cùng bộ bằng chứng trực quan, [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/) và [Nghiên cứu điển hình 01](../demos/01-fnb-sora-rooftop.md).
