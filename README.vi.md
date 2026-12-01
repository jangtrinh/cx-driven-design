# Thiết kế UI/UX Dẫn dắt bởi Trải nghiệm Khách hàng (CX-Driven Design)

[English](README.md) | [Tiếng Việt](README.vi.md)

**Prototype Tham chiếu Trực tiếp:** [SORA Rooftop — Đặt bàn, Chỗ ngồi & Khung cảnh](https://jangtrinh.github.io/cx-driven-design/)  
**Tài liệu Thực hành Đồng hành:** [Khung Phương pháp CX-Driven Design](https://jangtrinh.github.io/cx-driven-design/framework.html)

CX-Driven Design là phương pháp luận kỹ thuật và kho tri thức mã nguồn mở giúp chuyển hóa các điểm nghẽn Trải nghiệm Khách hàng (CX) trong thế giới vật lý thành kiến trúc giao diện (UI) có tính xác định. Thay vì thiết kế giao diện đặt chỗ như một biểu mẫu CRUD khô khan bọc trong bộ thư viện component đẹp mắt, khung phương pháp này suy xuất mọi khung nhìn, thao tác trực tiếp, ràng buộc hình học và biên bản bàn giao vận hành từ chính những lo âu thực tế mà khách hàng gặp phải trước, trong và sau khi đến điểm dịch vụ. Đặt nền tảng trên [Nguyên lý Gốc & Tư duy Thực hành](knowledge/00-first-principles.vi.md) ([English](knowledge/00-first-principles.md)), phương pháp này kết hợp kiến trúc 5 tầng với bộ đặc tả chuẩn về dữ liệu không gian, công thái học, tương tác và kiểm thử QA.

---

## Bằng chứng từ Prototype Thực tế (SORA Rooftop v5)

Bản triển khai tham chiếu tại [`docs/index.html`](docs/index.html) mô phỏng nhà hàng tầng 28 gồm 19 bàn, 5 phân khu âm thanh/tầm nhìn, 5 khung giờ ánh sáng trong ngày và thông số nhân trắc học của từng vị khách.

| Mặt bằng Sảnh & Định hướng Lối đi | Phát hiện Xung đột Công thái học (Ghế băng `M1`) |
| --- | --- |
| ![Mặt bằng Sảnh SORA Rooftop](docs/assets/preview-hall.png) | ![Phát hiện Xung đột Khoảng để chân](docs/assets/preview-seats-clash.png) |
| Mặt bằng isometric Hairline 19 bàn đặt ngay dưới đường chân trời Manhattan thực tế, hiển thị rõ lối vào (`ENTRANCE`), quầy đón (`HOST`) và khu vệ sinh (`WC`). | Thông số khách (`192 cm / 118 kg`) kích hoạt cảnh báo đỏ `Booth clash` do vượt giới hạn khoảng để chân `44 cm` của ghế băng, kèm nút sửa một chạm `Move to open ends`. |

| Phân bổ Chỗ ngồi Bàn tròn (`W4`) | Chuyển Góc nhìn Nội thất theo Khu vực (`Wine Lounge`) |
| --- | --- |
| ![Chỗ ngồi Bàn tròn](docs/assets/preview-seats-round.png) | ![Góc nhìn Nội thất Wine Lounge](docs/assets/preview-lounge.png) |
| Thuật toán chia cung bàn tròn (`120 × 120 cm`) kiểm tra độ rộng vai theo chu vi thực tế và ẩn hoàn toàn nhãn trạng thái thừa khi chỗ ngồi đạt chuẩn. | Chọn bàn `L1` hoặc `L2` tự động chuyển lớp chân trời sang không gian hầm rượu gỗ óc chó (`52 dB`) và giữ HUD thu gọn để đổi bàn nhanh. |

---

## Khung Phương pháp CX-to-UI 5 Tầng

Mọi giao diện dịch vụ vật lý hoặc giao dịch khó đảo ngược đều được cấu trúc qua năm tầng kiểm chứng:

1. **Tầng 1 — Kiểm toán Lo âu & Kỳ vọng (Anxiety & Expectation Audit):** Xác định các quyết định khó sửa, độ nhạy cảm giác quan, sai khác thể trạng và điểm mù định hướng trước khi vẽ wireframe.
2. **Tầng 2 — Bằng chứng Cảm quan & Thời gian (Sensory & Temporal Proof):** Thay thế thư viện ảnh tĩnh bằng **Living Horizon** đồng bộ theo khung giờ (`08:30` đến `21:00`), góc nhìn theo bàn (`panOffset`), khung kính và nhãn độ ồn (`50 dB` đến `68 dB`).
3. **Tầng 3 — Thao tác Trực tiếp Trên Vật thể (Direct On-Object Manipulation):** Gom toàn bộ điều khiển vào một Thanh Lệnh Đáy Duy Nhất (Bottom Command Dock) và cho phép chạm trực tiếp lên bàn, ghế, vị trí trống isometric được sắp thứ tự chiều sâu 3D AABB (`topoSortSolids`).
4. **Tầng 4 — Ràng buộc Vật lý & Công thái học (Physical & Ergonomic Constraints):** Tính toán khoảng trống thực (`widthCm`, `legroomCm`, `boothSide`, ghép bàn) từ chiều cao, cân nặng hoặc nhu cầu xe lăn. Chỉ hiển thị huy hiệu cảnh báo **khi thực sự có lỗi**; tuyệt đối không gắn nhãn thừa như "Thoải mái".
5. **Tầng 5 — Biên bản Bàn giao Vận hành (Operations Handoff Brief):** Đóng gói mọi lựa chọn không gian thành chỉ dẫn vận hành cụ thể (số ghế, kích thước sau ghép, vị trí đầu bàn/lối đi) gửi thẳng cho lễ tân khi xác nhận đặt chỗ.

Xem đặc tả đầy đủ tại [`framework/cx-to-ui-framework.vi.md`](framework/cx-to-ui-framework.vi.md) và tiêu chí áp dụng tại [`framework/decision-matrix.md`](framework/decision-matrix.md).

---

## Cấu trúc Kho lưu trữ

| Đường dẫn | Mục đích |
| --- | --- |
| [`knowledge/00-first-principles.vi.md`](knowledge/00-first-principles.vi.md) | 7 Nguyên lý Gốc và Mô hình Tư duy 5 Câu hỏi cho giao diện dịch vụ vật lý ([English](knowledge/00-first-principles.md)) |
| [`knowledge/01-why-cx-drives-uiux.vi.md`](knowledge/01-why-cx-drives-uiux.vi.md) | Vì sao thư viện component chuẩn vẫn thất bại trước bài toán CX vật lý ([English](knowledge/01-why-cx-drives-uiux.md)) |
| [`knowledge/02-cx-failure-patterns.vi.md`](knowledge/02-cx-failure-patterns.vi.md) | 6 phản mẫu CX phổ biến và cách khắc phục mang tính xác định ([English](knowledge/02-cx-failure-patterns.md)) |
| [`framework/cx-to-ui-framework.vi.md`](framework/cx-to-ui-framework.vi.md) | Đặc tả 5 tầng CX-to-UI kèm hợp đồng thiết kế và kiểm thử ([English](framework/cx-to-ui-framework.md)) |
| [`framework/decision-matrix.md`](framework/decision-matrix.md) | Ma trận song ngữ quyết định khi nào cần UI Không gian/Cảm quan hay biểu mẫu thường |
| [`specs/01-spatial-data-schema.md`](specs/01-spatial-data-schema.md) | Đặc tả chuẩn cấu trúc dữ liệu không gian TypeScript/JSON cho khu vực, bàn, ánh sáng và bàn giao |
| [`specs/02-ergonomic-and-constraint-engine.md`](specs/02-ergonomic-and-constraint-engine.md) | Đặc tả chuẩn công thức nhân trắc học, khoảng trống, phát hiện xung đột và ghép bàn |
| [`specs/03-interaction-and-ia-spec.md`](specs/03-interaction-and-ia-spec.md) | Đặc tả chuẩn kiến trúc thông tin (IA), Living Horizon, Bottom Command Dock, `topoSortSolids` và hit-testing |
| [`specs/04-verification-and-qa-spec.md`](specs/04-verification-and-qa-spec.md) | Đặc tả chuẩn cổng kiểm thử QA, đo bố cục, kiểm tra liên kết và ma trận ảnh chụp 5 trạng thái |
| [`workflows/cx-discovery-to-prototype.vi.md`](workflows/cx-discovery-to-prototype.vi.md) | Quy trình 6 pha từ phân tích thực địa đến SORA v1–v5 ([English](workflows/cx-discovery-to-prototype.md)) |
| [`skills/cx-driven-ui/SKILL.md`](skills/cx-driven-ui/SKILL.md) | Skill Lõi đa ngành 2 chế độ (`Brainstorm Mode` + `Build Mode` với 5 Bất biến CX Phổ quát và bắt buộc chụp ảnh kiểm chứng) |
| [`skills/cx-driven-ui/references/brainstorm-protocol.md`](skills/cx-driven-ui/references/brainstorm-protocol.md) | Quy trình Brainstorm ở Chế độ 1 cho mọi ngành: chẩn đoán qua 4 Nhóm Nỗi Lo và đề xuất Ma trận Giải pháp 3 Tầng |
| [`skills/cx-driven-ui/references/patterns/spatial-and-booking.md`](skills/cx-driven-ui/references/patterns/spatial-and-booking.md) | Gói Mẫu Ngữ cảnh cho Living Horizon, 3D AABB `topoSortSolids`, công thái học và đặt chỗ không gian |
| [`skills/cx-driven-ui/references/patterns/financial-and-risk.md`](skills/cx-driven-ui/references/patterns/financial-and-risk.md) | Gói Mẫu Ngữ cảnh cho Fintech, thanh toán, hợp đồng, khóa an toàn giao dịch khó đảo ngược và biên nhận minh bạch |
| [`skills/cx-driven-ui/references/patterns/temporal-and-service.md`](skills/cx-driven-ui/references/patterns/temporal-and-service.md) | Gói Mẫu Ngữ cảnh cho y tế, logistics, dòng thời gian SLA, tải chờ và phiếu chuẩn bị dịch vụ |
| [`skills/cx-driven-ui/references/patterns/ecommerce-and-config.md`](skills/cx-driven-ui/references/patterns/ecommerce-and-config.md) | Gói Mẫu Ngữ cảnh cho cấu hình sản phẩm, kiểm tra tương thích, đối chiếu biến thể và quy cách hoàn tất đơn |
| [`skills/cx-driven-ui/references/cx-anxiety-checklist.md`](skills/cx-driven-ui/references/cx-anxiety-checklist.md) | Danh mục kiểm toán CX phổ quát 20 điểm trước khi lập trình: kỳ vọng, vừa vặn, thời gian, rủi ro tài chính/nhận thức và bàn giao |
| [`skills/cx-driven-ui/references/industry-blueprints.md`](skills/cx-driven-ui/references/industry-blueprints.md) | Ma trận ánh xạ đa ngành sang các Gói Mẫu Ngữ cảnh (Fintech, SaaS, TMĐT, Logistics, Y tế và 6 ngành dịch vụ vật lý) |
| [`demos/01-fnb-sora-rooftop.md`](demos/01-fnb-sora-rooftop.md) | Phân tích kỹ thuật chi tiết bản live [`docs/index.html`](docs/index.html) (SORA Rooftop v5) |
| [`demos/02-hotel-room-preview.md`](demos/02-hotel-room-preview.md) | Bản thiết kế đặt phòng khách sạn: hướng nắng theo giờ, bản đồ ồn, công thái học bàn/giường |
| [`demos/03-aviation-seat-experience.md`](demos/03-aviation-seat-experience.md) | Bản thiết kế chọn ghế máy bay: khoảng gối/vai, lệch cửa sổ thân tàu, chói nắng, ồn bếp |
| [`demos/04-healthcare-clinic-journey.md`](demos/04-healthcare-clinic-journey.md) | Bản thiết kế hành trình phòng khám: tiếp cận từ bãi xe, tải cảm giác phòng chờ, phiếu chuẩn bị |
| [`demos/05-theater-and-events.md`](demos/05-theater-and-events.md) | Bản thiết kế rạp hát & sự kiện: nón tầm nhìn sân khấu, vùng âm học, kiểm tra người cao ngồi trước |
| [`demos/06-heritage-train-hue-danang.md`](demos/06-heritage-train-hue-danang.md) | Tàu Di sản Huế – Đà Nẵng — Case của Tùng Đường: hướng tàu chạy, phía Biển/Núi, cảnh báo ngồi ngược kèm đổi ghế 1 chạm và góc nhìn 3D "Ngồi thử" |
| [`docs/`](docs/index.html) | Mã nguồn HTML tự chạy, Hairline SVG kernel và bộ ảnh chụp kiểm chứng thực tế |

### Prototype Cộng đồng: Tàu Di sản Huế – Đà Nẵng (Case của Tùng Đường)

Lấy cảm hứng từ phân tích CX chọn ghế rạp hát tại [`demos/05-theater-and-events.md`](demos/05-theater-and-events.md) và xuất phát từ chính nỗi ức chế khi tự đặt vé tàu, **Tùng Đường** đã xây dựng prototype đặt vé cho **Tàu Di sản Huế – Đà Nẵng** nhằm giải quyết bài toán ghế cố định quay ngược chiều trên toa tàu: hiển thị mũi tên hướng tàu chạy và chiều từng ghế, gắn nhãn **Bên Biển / Bên Núi** trực tiếp trên sơ đồ, cảnh báo ngay khi bấm nhầm ghế ngược kèm nút đổi ghế xuôi 1 chạm, và chế độ **"Ngồi thử" 3D** bay camera vào đúng chỗ ngồi. Xem phân tích chi tiết tại [`demos/06-heritage-train-hue-danang.md`](demos/06-heritage-train-hue-danang.md) hoặc [xem video demo](https://www.facebook.com/reel/1417221887150284).

---

## Khởi chạy nhanh & Cài đặt Agent Skill

### 1. Chạy Prototype trực tiếp trên máy

Phục vụ thư mục `docs/` bằng bất kỳ máy chủ tĩnh nào:

```bash
git clone https://github.com/jangtrinh/cx-driven-design.git
cd cx-driven-design
python3 -m http.server 4173 --directory docs
```

Mở `http://localhost:4173`. Có thể kiểm tra nhanh các trạng thái qua tham số URL như `?mode=arrange&preset=broad4`, `?mode=arrange&preset=overflow7`, `?table=L1&mode=preview`, hoặc `?static=1`.

### 2. Cài đặt Agent Skill Lõi 2 Chế Độ

Sao chép `skills/cx-driven-ui` vào thư mục skills của agent trong dự án (ví dụ `.agents/skills/`):

```bash
mkdir -p .agents/skills
cp -R skills/cx-driven-ui .agents/skills/cx-driven-ui
```

[`skills/cx-driven-ui/SKILL.md`](skills/cx-driven-ui/SKILL.md) hoạt động như một **Skill Lõi đa ngành 2 chế độ**:

- **Chế độ 1 — Brainstorm Mode** ([`brainstorm-protocol.md`](skills/cx-driven-ui/references/brainstorm-protocol.md)): Dẫn dắt khám phá CX tương tác cho mọi lĩnh vực (SaaS, Fintech, Thương mại điện tử, Logistics, Y tế, Du lịch, F&B) bằng cách phân loại điểm nghẽn theo **4 Nhóm Nỗi Lo**, chấm mức độ khó đảo ngược và đề xuất **Ma trận Giải pháp CX 3 Tầng** trước khi lập trình.
- **Chế độ 2 — Build Mode** ([`SKILL.md`](skills/cx-driven-ui/SKILL.md)): Thực thi **5 Bất biến CX Phổ quát** (ẩn cảnh báo khi đạt chuẩn, Một Bề Mặt Chân Lý Duy Nhất, kiểm tra ràng buộc thực tế, một font chữ thống nhất, đầu ra bàn giao vận hành kèm bắt buộc chụp ảnh kiểm chứng) và nạp đúng **Gói Mẫu Ngữ cảnh** theo nhu cầu bài toán:
  - [`patterns/spatial-and-booking.md`](skills/cx-driven-ui/references/patterns/spatial-and-booking.md) — Living Horizon, sắp thứ tự chiều sâu 3D AABB `topoSortSolids`, công thái học và đặt chỗ không gian.
  - [`patterns/financial-and-risk.md`](skills/cx-driven-ui/references/patterns/financial-and-risk.md) — Fintech, thanh toán, đối soát phí/rủi ro khó đảo ngược và biên nhận cam kết rõ ràng.
  - [`patterns/temporal-and-service.md`](skills/cx-driven-ui/references/patterns/temporal-and-service.md) — Logistics, y tế, mốc thời gian SLA, giảm tải chờ đợi và phiếu chuẩn bị đón tiếp.
  - [`patterns/ecommerce-and-config.md`](skills/cx-driven-ui/references/patterns/ecommerce-and-config.md) — Trình cấu hình sản phẩm, kiểm tra độ vừa/tương thích, đối chiếu biến thể và thông số đóng gói giao nhận.

**Câu lệnh mẫu gọi Brainstorm Mode:**

```text
Use skills/cx-driven-ui/SKILL.md in Brainstorm Mode to diagnose customer anxieties in our [checkout / onboarding / booking] flow across the 4 archetypes and propose a 3-tier CX-driven solution matrix before coding.
```

---

## Giấy phép

Phát hành theo [Giấy phép MIT](LICENSE). Bản quyền (c) 2026 Jang Trinh.
