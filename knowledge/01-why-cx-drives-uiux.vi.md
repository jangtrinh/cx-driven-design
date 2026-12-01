# Vì sao Trải nghiệm Khách hàng (CX) Phải Dẫn dắt Kiến trúc UI/UX

[English](01-why-cx-drives-uiux.md) | [Tiếng Việt](01-why-cx-drives-uiux.vi.md)

**Điều hướng:** [Sáu Phản mẫu Thất bại CX](02-cx-failure-patterns.vi.md) · [Khung Phương pháp 5 Tầng](../framework/cx-to-ui-framework.vi.md) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/) · [README](../README.vi.md)

Các hệ thống thiết kế hiện đại làm rất tốt việc chuẩn hóa giao diện: tỷ lệ khoảng cách, độ tương phản màu sắc, vòng focus và trạng thái nút bấm. Tuy nhiên, rất nhiều ứng dụng đặt chỗ dùng bộ component sạch đẹp vẫn thất bại ngay khoảnh khắc khách hàng bước qua cánh cửa điểm dịch vụ.

Nguyên nhân hiếm khi nằm ở độ tinh xảo của pixel. Vấn đề nằm ở sự mù mờ về kiến trúc đối với thực tế vật lý mà giao diện đang đại diện.

---

## 1. Khoảng trống Kỳ vọng (Ảnh Truyền thông vs. Thực tế Chỗ ngồi)

Phần lớn giao diện nhà hàng, khách sạn và rạp hát tách rời **phần truyền cảm hứng** khỏi **phần chọn chỗ**. Trang chủ chạy 5 ảnh chụp góc rộng lúc hoàng hôn rực rỡ vào một ngày vắng khách. Ba bước sau, người dùng chọn `"Bàn cửa sổ — 2 khách"` trong danh sách thả xuống hoặc bấm vào ô chữ nhật phẳng ghi `T-14` cho khung giờ `21:00`.

Bốn sai lệch lập tức xuất hiện:

- **Sai lệch thời gian:** Một nhà hàng tầng thượng chụp lúc `17:30` hoàn toàn khác với mặt kính phản chiếu tối đen lúc `21:00`, hay ánh nắng gắt chiếu thẳng vào phòng khách sạn hướng Đông lúc `08:30`.
- **Sai lệch phân khu:** Trong một không gian nhiều khu vực, đặt `"Chef's Counter"` hoặc `"Wine Lounge"` hoàn toàn không nhìn ra đường chân trời bên ngoài. Hiển thị ảnh toàn cảnh thành phố cho một vị trí quay mặt vào bếp mở (`68 dB`, hơi nóng từ quầy pass) tạo ra hụt hẫng ngay khi nhận bàn.
- **Sai lệch tầm nhìn:** Trên máy bay (ghế `14A` nằm ngay hộp cánh) hay trong nhà hát (mái ban công che khuất phần trên sân khấu), cùng một biểu tượng ghế lại che giấu những chân trời thị giác hoàn toàn khác nhau.

Khi UI coi bối cảnh cảm quan là ảnh trang trí thay vì dữ liệu trạng thái gắn với từng lựa chọn, người dùng phải tự gánh rủi ro kiểm chứng.

---

## 2. Lo âu Không gian (Những Câu hỏi Vật lý Bị Bỏ ngỏ)

Trước khi thanh toán hoặc cam kết một buổi tối khó đổi lịch, khách hàng dịch vụ vật lý luôn mang theo những câu hỏi không gian mà biểu mẫu truyền thống bỏ qua:

- *Lối vào nằm ở đâu so với bàn này, và dòng người đi lại có va vào lưng ghế của tôi không?*
- *Nếu chọn góc yên tĩnh, đường đi tới nhà vệ sinh (`WC`) có phải băng ngang qua giữa sảnh chính không?*
- *Phòng khách sạn này có đối diện cụm thang máy, nằm ngay trên khu bốc dỡ hàng hay sát quán bar tầng thượng không?*
- *Tại phòng khám, bệnh nhân phải đi qua bao nhiêu bậc thềm và phòng chờ giữa bãi đỗ xe và phòng khám?*

Trong [prototype tham chiếu SORA Rooftop](../docs/index.html), một sơ đồ 19 bàn nếu thiếu ký hiệu định hướng sẽ buộc khách tự đoán chiều không gian. Khi đưa mũi tên lối vào (`ENTRANCE`), quầy lễ tân (`HOST`) và hốc vệ sinh (`WC`) góc Tây-Nam trực tiếp lên mặt bằng isometric, lưới tọa độ trừu tượng lập tức trở thành bản vẽ kiến trúc dễ đọc. Khách giải tỏa lo âu định hướng chỉ trong một cái nhìn mà không cần mở mục hỏi đáp.

---

## 3. Sai khác Công thái học (Ảo tưởng về Cơ thể Trung bình)

Các hệ thống đặt chỗ thường coi ghế là con số đếm nhị phân (`2 khách = 2 ghế`). Nội thất ngoài đời có kích thước cố định, còn cơ thể con người biến thiên rất rộng:

- **Hình học bàn vs. quy mô nhóm:** Bàn cửa sổ `95 × 80 cm` (`W2`) vừa đẹp cho 2 người, có thể kê thêm 1 ghế (`maxChairs: 3`), nhưng bất khả thi cho 4 người trừ khi ghép với `W3` (`150 × 85 cm`).
- **Giới hạn ghế băng (banquette):** Ghế băng cố định (như `M1`–`M4` có `boothSide: "top"` trong SORA Rooftop) khóa khoảng để chân ở mức `44 cm`. Với vị khách cao `192 cm` (cần `legroomCm = 58 cm` theo mô hình nhân trắc của prototype), việc xếp 4 người chuẩn vào `M1` vẫn gây kẹt đầu gối vào gầm bàn dù hệ thống báo "còn 4 chỗ".
- **Bề ngang vai & bàn tròn:** Bàn tròn (`W4`, đường kính `120 cm`) chia chu vi vòng ghế (`Math.PI * (dims.lengthCm + 44)`) cho tổng số người ngồi. Ba khách vai rộng có biên độ thoải mái khác hẳn năm khách vóc dáng trung bình.
- **Thiết bị hỗ trợ di chuyển:** Khách dùng xe lăn cần khoảng sàn trống (`86 cm` rộng, `66 cm` khoảng chân, vị trí sát lối đi), không thể xếp vào ghế băng cố định hoặc góc khuất giữa dãy bàn.

Phớt lờ sai khác cơ thể đẩy khách vào tình huống thương lượng gượng gạo với lễ tân, tiếp viên hoặc nhân viên dẫn chỗ ngay tại cửa.

---

## 4. Đứt gãy Bàn giao Vận hành

Ngay cả khi giao diện cho phép nhập ghi chú, hầu hết hệ thống đẩy chúng vào một ô văn bản tự do (`"nhóm có người cao, cần góc thoáng"`) — thứ rất dễ bị cắt chữ trên màn hình POS hoặc bị bỏ sót khi chuẩn bị ca.

Khi thiếu **Biên bản Bàn giao Vận hành (Operations Handoff Brief)** có cấu trúc:

- Lễ tân chỉ phát hiện lúc `19:28` rằng nhóm 7 khách đã đặt bàn 5 chỗ (`M6`) mà chưa rút thêm ghế dự phòng.
- Hai bàn `M1 + M2` chưa được ghép nối sẵn trước giờ khách tới.
- Tổ bay hoặc nhân viên rạp hát chỉ biết yêu cầu chỗ xe lăn khi hành khách đang lên cửa, thay vì bố trí từ khâu phân luồng.

CX-Driven Design khép kín vòng lặp: toàn bộ trạng thái không gian khách đã tinh chỉnh (`activeChairCount`, mã bàn ghép, kích thước `lengthCm × depthCm` và các vị trí `needsAisle`) được biên dịch trực tiếp thành **Host Prep Brief** ngay trong hộp thoại xác nhận.

---

## Nguyên lý Cốt lõi

> Thư viện component chuẩn giải quyết **vệ sinh điểm ảnh**. Kiến trúc UI/UX dẫn dắt bởi CX giải quyết **sự chắc chắn vật lý**: chứng minh khách sẽ thấy và nghe gì, cho phép kiểm thử sự vừa vặn của cả nhóm và bàn giao chính xác cấu hình cho đội vận hành trước giờ đón khách.

---

**Tiếp theo:** [Sáu Phản mẫu Thất bại CX](02-cx-failure-patterns.vi.md) · [Khung Phương pháp 5 Tầng](../framework/cx-to-ui-framework.vi.md) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/) · [English](01-why-cx-drives-uiux.md)
