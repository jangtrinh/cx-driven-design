# Nguyên lý Gốc & Tư duy Thực hành

[README](../README.vi.md) | [English](00-first-principles.md) | [Vì sao CX dẫn dắt UI/UX](01-why-cx-drives-uiux.vi.md) | [Khung 5 Tầng](../framework/cx-to-ui-framework.vi.md) | [Tổng quan Đặc tả](../specs/01-spatial-data-schema.md) | [Live Demo](https://jangtrinh.github.io/cx-driven-design/)

Trước khi chọn thư viện component, phác thảo wireframe hay viết CSS bố cục, đội ngũ sản phẩm cần một nền tảng kỹ thuật lý giải vì sao giao diện dịch vụ vật lý thành công hay thất bại. Phần lớn công cụ đặt chỗ không hỏng vì nút bấm xấu, mà hỏng vì mô hình hóa không gian vật lý như một biểu mẫu trừu tượng.

Tài liệu này xác lập **7 Nguyên lý Gốc** của Thiết kế Dẫn dắt bởi Trải nghiệm Khách hàng (CX-Driven Design) và **Mô hình Tư duy 5 Câu hỏi** để kiểm toán, thiết kế và kiểm chứng giao diện trong các lĩnh vực ẩm thực, đường sắt, hàng không, khách sạn, rạp hát và y tế.

---

## Phần 1: 7 Nguyên lý Gốc của CX-Driven Design

### Nguyên lý 1: Thực tế Đi trước Giao diện (Reality Precedes Interface)

**Quy luật cốt lõi:** UI không phải là sản phẩm. UI là bản hợp đồng mô phỏng và kiểm chứng trước giờ đến cho một khung giờ vật lý, tầm nhìn, độ ồn, nhiệt độ và chiếc ghế thực tế mà khách sắp ngồi.

Khi ứng dụng nhà hàng chạy năm bức ảnh hoàng hôn rực rỡ phía trên hộp chọn `Bàn cửa sổ — 2 khách`, giao diện đã tách rời phần cảm hứng khỏi cam kết thực tế. Trong **SORA Rooftop v5**, khi chọn `W2` (`Skyline Window`) lúc `19:30 Twilight`, đường chân trời chuyển sang ánh sáng chạng vạng qua khung kính; nhưng khi chọn `K1` (`Chef's Counter`), chân trời lập tức đổi sang quầy bếp mở quay vào trong (`68 dB`) vì chỗ ngồi đó không hề nhìn ra thành phố. Tương tự trong **Hotel Room Preview**, phòng tầng 3 hướng sân trong không được mượn ảnh penthouse tầng 20.

- **Điểm gãy thường gặp:** Coi bối cảnh môi trường là ảnh trang trí tiếp thị thay vì dữ liệu trạng thái gắn với từng chỗ ngồi hoặc phòng.
- **Hệ quả kiến trúc:** Ràng buộc trực tiếp tài nguyên hình ảnh, bộ lọc ánh sáng, chỉ số độ ồn (`dB`) và góc cắt tầm nhìn vào mã đơn vị vật lý và khung giờ đặt chỗ.

---

### Nguyên lý 2: Độ Bất khả Nghịch Quyết định Chiều sâu Kiểm chứng (Irreversibility Dictates Proof Depth)

**Quy luật cốt lõi:** Càng khó đổi chỗ, rời đi hoặc sửa sai sau khi đến nơi, bằng chứng cảm quan và hình học trước khi đặt càng phải sâu.

Không phải giao dịch nào cũng cần mô hình không gian. Mua một ly cà phê mang đi rất dễ khắc phục nếu nhầm; nhưng cam kết một khoảng thời gian vật lý không thể hoàn tác thì không:

| Lĩnh vực | Cam kết Bất khả Nghịch | Bằng chứng Bắt buộc Trước khi Đặt |
| --- | --- | --- |
| **Tàu Di sản Huế – Đà Nẵng** (Tùng Đường) | Chặng đường biển 3 giờ qua đèo Hải Vân khi tàu đã kín chỗ (`HĐ1`–`HĐ4`) | Mũi tên hướng tàu chạy, nhãn ray `Bên Biển` / `Bên Núi`, ký hiệu xuôi/ngược trên từng ghế và camera 3D **"Ngồi thử"** ngang tầm mắt |
| **SORA Rooftop v5** | Bữa tối sinh nhật tối thứ Sáu kín bàn (`19:30`), cọc `€10`–`€15/khách` | Định hướng mặt bằng (`ENTRANCE`, `HOST`, `WC`), chân trời theo đúng giờ đặt, kiểm tra vừa vặn nhân trắc |
| **Hàng không** (`demos/03`) | Chuyến bay 4–14 giờ sau khi đóng cửa khoang | Độ lệch cửa sổ thân tàu (phát hiện hàng `11A` vách kín), khoảng duỗi đùi (`femurCm`), hướng chói nắng và độ ồn gần bếp/toilet |
| **Rạp hát & Sự kiện** (`demos/05`) | Vé không hoàn hủy gắn chặt vào một suất diễn | Tia tầm nhìn từ cao độ hàng ghế vượt qua đầu khách phía trước, phần mái ban công che khuất, khoảng cách tới loa `PA` |
| **Khách sạn & Phòng khám** (`demos/02`, `04`) | Kỳ lưu trú nhiều đêm hoặc lịch khám ngoại trú khó dời | Độ chói nắng theo hướng phòng và giờ, độ ồn ban đêm cạnh thang máy, vòng xoay xe lăn `150 cm` từ điểm trả khách tới bàn khám |

Khi việc đổi chỗ tại chỗ gây ngượng ngùng, tốn thêm phí hoặc hỏng cả trải nghiệm, việc chỉ hiển thị mã chữ phẳng là một lỗi kiến trúc.

---

### Nguyên lý 3: Không Tồn tại Con người Trung bình (No Average Human Exists)

**Quy luật cốt lõi:** Thiết kế cho một vị khách "trung bình" giả định (cao `170 cm`, đi lại bình thường, nhóm `2` người) chắc chắn gây vỡ trải nghiệm ở các biên thực tế.

Các hệ thống đặt chỗ thông thường coi ghế là số nguyên không kích thước (`4 khách -> 4 ghế`). Nội thất ngoài đời lại có giới hạn cứng tính bằng centimet:

- **Giới hạn ghế băng (banquette):** Trong SORA Rooftop v5, các bàn `M1`–`M4` (`boothSide: "top"`) khóa khoảng để chân tối đa ở mức `44 cm`. Một vị khách cao `192 cm` / nặng `118 kg` (cần `legroomCm = 58 cm`) dù được xếp vào bàn 4 người vẫn bị kẹt gối vào gầm bàn ngay cả khi hệ thống báo "còn 4 chỗ".
- **Độ chật theo chu vi bàn tròn:** Bàn tròn `W4` (`120 × 120 cm`) chia vòng ghế hiệu dụng (`Math.PI * (120 + 44)`) cho tổng số người ngồi; khách vai rộng sẽ chạm va vào nhau trước khi chạm trần số ghế danh nghĩa.
- **Thiết bị hỗ trợ di chuyển:** Chỗ xe lăn cần bề ngang `86 cm`, khoảng để chân `66 cm` và lối tiếp cận không vướng cản (`needsAisle: true`), hoặc cửa rộng `>= 90 cm` và bán kính xoay `150 cm` trong phòng khách sạn và phòng khám.
- **Vượt sức chứa nhóm:** Nhóm `7` khách đặt bàn `M6` (`5` chỗ) không thể tự nhét thêm `2` ghế nếu chưa ghép hình học với bàn kế cận (`M3 + M6` hoặc `T2 + T3`).

Hệ thống phải mô hình hóa biến thiên cơ thể và hình học nhóm một cách tường minh qua preset nhanh (`Standard`, `Tall / Broad`, `Wheelchair`) và thông số tùy chỉnh (`heightCm`, `weightKg`), thay vì ẩn sau con số trung bình.

---

### Nguyên lý 4: Hiển thị Vật lý, Không Hiển thị Nhãn Mù (Show Physics, Not Labels)

**Quy luật cốt lõi:** Thay thế mã định danh vô nghĩa (`Bàn 14`, `Toa 2 · Ghế 18`, `Phòng 402`, `Khu B · Hàng G`) bằng tín hiệu vật lý đo lường được: vector chuyển động, mũi tên hướng ghế, biên khoảng trống theo `cm`, vùng `dB` và ánh sáng theo từng giờ.

Nhãn mã đòi hỏi kinh nghiệm truyền miệng hoặc phải lên diễn đàn đọc review trước; vật lý thì tự chứng minh trong một cái nhìn:

- **Hướng tàu và chiều ghế:** Trên Tàu Di sản Huế – Đà Nẵng của Tùng Đường, ghế cố định chia làm hai nửa đối đầu nhau khiến gần một nửa số ghế mỗi toa chạy ngược chiều tùy tuyến (`Huế -> Đà Nẵng` hay `Đà Nẵng -> Huế`). Việc gắn mũi tên hướng đoàn tàu, ký hiệu xuôi/ngược ngay trên từng ghế và nhãn địa lý **Bên Biển / Bên Núi** dọc mạn toa triệt tiêu hoàn toàn việc đoán mò.
- **Âm thanh và định vị không gian:** SORA Rooftop hiển thị mức độ ồn thực tế (`Quiet · 50 dB` ở dãy cửa sổ, `Warm · 52 dB` ở Wine Lounge, `Lively · 68 dB` ở Chef's Counter) cùng các mốc định hướng (`ENTRANCE`, `HOST`, `WC`).
- **Thứ tự chiều sâu 3D chính xác:** Trên mặt bằng isometric, thuật toán sắp xếp topo khối hộp 3D (`topoSortSolids`) đảm bảo chân bàn không đâm xuyên mặt bàn và ghế gần không bị vẽ khuất sau ghế xa.

---

### Nguyên lý 5: Một Bề mặt Chân lý Duy nhất, Thao tác Trực tiếp trên Vật thể (One Surface of Truth, Direct On-Object Control)

**Quy luật cốt lõi:** Giữ ánh mắt và con trỏ của người dùng neo tại mặt bằng không gian; gom toàn bộ bộ lọc nhóm, giờ, lựa chọn, chế độ xem và nút xác nhận vào một Thanh Điều khiển Đáy duy nhất (Single Bottom Command Dock).

Giao diện phân mảnh xé nhỏ sự chú ý qua thanh lọc phía trên, ngăn kéo bên cạnh, bộ sưu tập ảnh bật lên và biểu mẫu thanh toán rời rạc. Mỗi lần mắt rời khỏi sơ đồ mặt bằng là một lần mất định hướng không gian.

- **Thanh Điều khiển Đáy duy nhất:** Trong SORA Rooftop v5, thanh đáy chứa số lượng khách, bộ chọn giờ (`08:30`–`21:00`), trạng thái bàn đang chọn (`W2 · €30`), tab chế độ (`Hall`, `Table Seats`, `Full View`) và nút xác nhận đặt chỗ.
- **Thao tác trực tiếp trên vật thể:** Khách chạm thẳng vào bàn trên mặt bằng sảnh, chạm thẳng vào từng ghế hoặc vòng sàn trống quanh bàn để xếp hoặc đổi chỗ từng người, hoặc bấm **"Ngồi thử"** ngay trên ghế toa tàu để đưa góc nhìn 3D vào đúng tầm mắt.
- **Kỷ luật kiểu chữ:** Dùng thống nhất một họ phông chữ xuyên suốt phần HUD HTML và nhãn kỹ thuật trên SVG để mọi thông số đo lường hòa thành một bề mặt thông tin liền mạch.

---

### Nguyên lý 6: Im lặng Khi An toàn, Chính xác Khi Tắc nghẽn (Silence When Safe, Precision When Blocked)

**Quy luật cốt lõi:** Giữ giao diện hoàn toàn im lặng khi mọi ràng buộc vật lý đều đạt; chỉ cảnh báo khi có va chạm thực sự và luôn đi kèm nút sửa nhanh 1 chạm có tính tất định.

Các huy hiệu màu xanh lá kiểu `"Thoải mái"`, `"Phù hợp"` hay `"Khuyên dùng"` làm nhiễu thị giác ở trạng thái bình thường và khiến người dùng chai lì với cảnh báo.

| Bối cảnh | Khi Đạt Chuẩn (Im lặng) | Khi Bị Chặn (Cảnh báo Chính xác) | Sửa nhanh 1 Chạm |
| --- | --- | --- | --- |
| **SORA Rooftop (Ghế băng `M1`)** | Ẩn thẻ trạng thái (`overall === "good"`) | Tô đỏ ghế băng và bóng người + `"Booth clash"` (giới hạn `44 cm` vs. `58 cm`) | `Move to open ends` (`L1` / `R1`) |
| **SORA Rooftop (`M6`, 7 khách)** | Ẩn thẻ khi đã ghép đủ chỗ | `"2 Unseated"` / báo tràn trên bàn `5` chỗ | `Merge M3 + M6` hoặc `Add N chairs` |
| **Tàu Di sản (Tùng Đường)** | Chấp nhận im lặng với ghế ngồi xuôi | Cảnh báo ngay trên ghế quay ngược (`dot(seatFacing, trainDirection) < 0`) | Đổi 1 chạm sang ghế tương đương ngồi xuôi |
| **Hàng không / Phòng khám** (`demos/03`, `04`) | Không hiện nhãn khi khoảng chân và lối đi đạt | `"Knee clash (-4 cm)"` hoặc `"High waiting load (64 dB)"` | `Jump to Exit 16A` hoặc `Select 08:00 Quiet Bay` |

---

### Nguyên lý 7: Lời hứa Số Không Có Hợp đồng Vận hành Là Lời Nói Dối (A Digital Promise Without an Operational Contract Is a Lie)

**Quy luật cốt lõi:** Mọi cấu hình bố trí, kích thước và định hướng mà khách đã kiểm chứng trên màn hình phải được biên dịch tất định thành Biên bản Bàn giao Vận hành (Operations Handoff Brief) trước giờ phục vụ.

Ô ghi chú tự do (`"nhóm có người cao, xếp chỗ rộng giúp"`) thường bị cắt bớt trên máy POS hoặc bị bỏ sót vào giờ cao điểm. Nếu màn hình đã cam kết một bàn ghép, việc đổi sang ghế đầu bàn, một ghế ngồi xuôi chiều bên biển hoặc khoảng xoay xe lăn `150 cm`, đội vận hành tại điểm phải nhận được đúng thông số thi công:

- **SORA Rooftop (`Host Prep Brief`):** `"Arrange 4 chairs (150×85 cm). Guest 1 (Wide clearance: 79cm / 58cm legroom); Guest 3 (Wide clearance: 73cm / 55cm legroom)."` (kèm mã bàn ghép chính xác như `M3 + M6` và vị trí sát lối đi).
- **Tàu Di sản:** Chốt rõ số toa, số ghế, trạng thái ngồi xuôi đã xác thực và mạn `Bên Biển` / `Bên Núi` — loại bỏ tranh cãi đổi chỗ với tiếp viên sau khi tàu chạy.
- **Khách sạn / Phòng khám / Rạp hát:** Xuất chỉ dẫn chuẩn bị cụ thể (`"Lắp giường King hở chân, giữ trống bán kính xoay 150 cm phía cửa sổ"`, `"Chuẩn bị bàn khám hạ thấp thủy lực + 1 ghế người thân"`, `"Mở chốt tay vịn lối đi ghế G14"`).

---

## Phần 2: Tư duy Thực hành — Mô hình 5 Câu hỏi

Dù bạn là người dùng đánh giá dịch vụ, PM lập phạm vi sản phẩm hay designer/kỹ sư xây dựng giao diện không gian, hãy chạy lần lượt năm câu hỏi này trước khi viết đặc tả hoặc mã nguồn.

### Câu hỏi 1: Rời mắt khỏi màn hình — nỗi hối tiếc sau khi đến nơi xảy ra ở đâu?

Tạm quên giao diện hiện tại trong năm phút và lần theo dòng thời gian vật lý của khách từ lúc bước tới cửa đến khi ra về. Tự hỏi:
- Khoảnh khắc nào khiến khách thốt lên *"Biết thế này tôi đã chọn chỗ khác"*?
- Ví dụ: tới nhà hàng lúc `21:00` mới thấy kính tối đen thay vì ảnh hoàng hôn (`SORA`), lên tàu kín chỗ mới biết phải ngồi giật lùi nhìn vách núi (`Tàu Di sản`), ngồi rạp hát sau một người cao `190 cm` dưới mái ban công (`Rạp hát`), hay nhận phòng khách sạn ngay đối diện tiếng chuông thang máy `62 dB` (`Khách sạn`).

### Câu hỏi 2: Những biến số vật lý nào (`thời gian`, `hướng`, `kích thước`, `âm thanh`, `định hướng lối đi`) đã bị làm phẳng thành một mã ID vô hồn?

Lấy từng nhãn trong dropdown hoặc mã ghế (`Bàn 14`, `Ghế 18`, `Phòng 300`, `11A`) và bóc tách các biến số bị giấu:
- **Thời gian:** Ánh sáng tự nhiên, góc chói nắng, mật độ đông đúc theo giờ.
- **Hướng:** Vector tàu chạy, hướng quay của ghế, mạn biển hay mạn núi, góc lệch sân khấu.
- **Kích thước:** Bề ngang (`cm`), khoảng để chân (`cm`), độ rộng cửa/lối đi (`cm`), khả năng ghép bàn.
- **Âm thanh & tải cảm quan:** Độ ồn nền (`dB`), hơi nóng bếp mở, ánh đèn huỳnh quang, lưu lượng qua lại trước cửa.
- **Định hướng lối đi:** Khoảng cách và vật cản từ `ENTRANCE`, `HOST`, thang máy, `WC` hay điểm trả khách.

### Câu hỏi 3: Khoảnh khắc Chân lý 3 giây nào giải tỏa do dự mà không cần mở 5 cửa sổ bật lên?

Thiết kế một bằng chứng thị giác trung tâm ngay trên màn hình chính để trả lời nỗi lo lớn nhất trong vòng ba giây:
- Ở **SORA Rooftop**, Chân trời Sống (Living Horizon) đổi ánh sáng theo giờ và đổi khung cảnh theo phân khu ngay phía trên mặt bằng isometric.
- Ở **Tàu Di sản của Tùng Đường**, mũi tên hướng tàu, hai dải nhãn `Bên Biển` / `Bên Núi` và chế độ **"Ngồi thử"** 3D chốt ngay hướng ngồi lẫn khung cảnh ngoài cửa sổ mà không rời khỏi sơ đồ toa.
- Ở **Phòng khám / Rạp hát**, đường dẫn từ sảnh đỗ xe hoặc tia tầm nhìn vượt qua hàng ghế trước giải tỏa ngay câu hỏi tiếp cận và khuất tầm nhìn.

### Câu hỏi 4: Điều gì bị gãy khi kiểm thử biên cực đoan (`192 cm`, `xe lăn`, `7 khách`, `ghế ngược chiều`, `21:00 đêm`)?

Đừng bao giờ chỉ kiểm thử kịch bản đẹp (`2` khách chuẩn lúc hoàng hôn). Hãy ép trạng thái không gian qua năm bài kiểm thử biên bắt buộc:
1. **Thể hình cao lớn (`192 cm / 118 kg`):** Ghế băng cố định hoặc hàng ghế máy bay có gây kẹt gối không?
2. **Xe lăn / thiết bị hỗ trợ (`86 cm` rộng, `66 cm` khoảng chân, `150 cm` vòng xoay):** Hệ thống có ép đúng vị trí sát lối đi và lộ trình không bậc thềm không?
3. **Tràn sức chứa nhóm (`7 khách` chọn bàn `5` chỗ):** Giao diện có gợi ý ghép bàn liền kề hoặc chặn rõ ràng không?
4. **Đảo ngược phương hướng (`ghế ngược chiều` / `chặng quay đầu`):** Bộ máy ràng buộc có phát hiện hướng ngược và đưa nút đổi 1 chạm không?
5. **Khung giờ bất lợi (`21:00 đêm` / `16:30 nắng hướng Tây` / `10:30 giờ cao điểm`):** Lớp cảm quan có rời khỏi ảnh ban ngày lý tưởng để phản ánh đúng điều kiện thực tế không?

### Câu hỏi 5: Bản đặc tả chuẩn bị chính xác nào sẽ tới tay lễ tân, tiếp viên tàu hay bộ phận buồng phòng?

Truy vết gói dữ liệu xác nhận xuống tận tay người cầm bảng kiểm tại hiện trường. Nếu trạng thái chốt đơn chỉ lưu `{ tableId: "M1", guests: 4 }` hoặc `{ seat: "18" }`, vòng lặp đã bị đứt. Hãy đảm bảo khi khách bấm xác nhận, hệ thống xuất ra đặc tả thi công đầy đủ gồm kích thước bàn/phòng, mã ghép, tổng số ghế, hướng ghế và khoảng trống tiếp cận.

---

**Tiếp theo:** [Vì sao CX dẫn dắt UI/UX](01-why-cx-drives-uiux.vi.md) -> [Khung Phương pháp 5 Tầng](../framework/cx-to-ui-framework.vi.md) -> [Đặc tả Dữ liệu Không gian](../specs/01-spatial-data-schema.md)
