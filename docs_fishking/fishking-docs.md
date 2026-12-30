# Fish King: docs và kiến thức đã học

Cập nhật lần cuối: 27/12/2026

File gồm 3 phần:

1. Docs về game fish-king
2. Kiến thức đã học (event, tính quà, chỉ số, spec, A/B test, bàn giao animation)
3. Phân tích game khác: Harvest King (đã thắng 10 level) và mẫu cho game tiếp theo

> Nguồn: phần 1 và 2 tổng hợp từ các cuộc trò chuyện trong project "làm game"; phần 3 có nguồn riêng. Số nào là ước tính hoặc giả định đều được ghi rõ.

---

## Phần 1. Docs game fish-king

### 1.1 Tổng quan

| Mục | Nội dung |
| --- | --- |
| Thể loại | Merge + auto-battle (ghép quân, quân tự đánh) |
| Bàn chơi | Bàn tròn 24 ô |
| Engine | Unity 2022.3.62f3 |
| Công cụ art | Spine, Photoshop, Figma |
| Thư mục project | `D:\start_up\ThaoTu\fish-king` |
| Thư mục animation hero | `D:\start_up\ThaoTu\fishking\asset\character\hero\animfordev` |

### 1.2 Nhân vật phe ta

| Tên | Hình dáng | Kiểu đánh | Ghi chú |
| --- | --- | --- | --- |
| hero11 | Cá cam | Cận chiến | Có skin 2 và 3, có thể dùng khi merge lên cấp |
| hero21 | Tôm | Đánh xa | Đang bắn mũi tên, có thể đổi sang ngọn giáo |

### 1.3 Quái

| Tên animation | Kiểu đánh | Dùng cho | Ghi chú |
| --- | --- | --- | --- |
| `mele1` | Cận chiến | Enemy/0, Enemy/2 | Chưa thấy chạy thử trong trận |
| `danhxa a 1` | Đánh xa (cái chai) | Enemy/1 | Ném viên đá cầm trên tay, đá rời tay ở 0,31 giây |

### 1.4 Chỉ số nhân vật

Chưa ghi vào docs. Cần lấy từ Google Sheet của game (tab Unit và tab Enemy).

| Nhân vật | HP | ATK | Tốc độ đánh | Tầm đánh | Tốc độ chạy | Kỹ năng |
| --- | --- | --- | --- | --- | --- | --- |
| hero11 | | | | | | |
| hero21 | | | | | | |
| mele1 | | | | | | |
| danhxa a 1 | | | | | | |

### 1.5 Việc còn mở (ghi nhận đến 26/12/2026)

- [ ] Google Sheet, tab Enemy, dòng id 1: cột `skeleton` cần là `1`
- [ ] Nếu tab Unit bị đổi lại: id 0 là hero11, id 1 là hero21
- [ ] Xem quái cận chiến chạy trong trận
- [ ] Quyết định hero21 bắn mũi tên hay phóng giáo
- [ ] Quyết định có dùng skin 2, 3 của hero11 khi merge không
- [ ] Kiểm tra lại icon chọn nhân vật (có thể đã bị đổi về bản cũ)

---

## Phần 2. Kiến thức đã học

### 2.1 Event dùng để làm gì

Mỗi event chỉ nên có **một mục tiêu chính**. Không trả lời được "event này tăng chỉ số nào" thì chưa nên làm.

| Mục tiêu | Event tiêu biểu | Chỉ số đo |
| --- | --- | --- |
| Giữ chân | Điểm danh, nhiệm vụ ngày/tuần, rương theo giờ | D1, D7, D30 |
| Dẫn dắt người mới | Event tân thủ 7 ngày, gói tân thủ | D1, D7, tỷ lệ nạp lần đầu |
| Tăng tương tác | Leo hạng, thu thập, chế độ giới hạn, đua tiến trình | Thời gian chơi, số phiên/ngày |
| Kiếm tiền | Battle Pass, Chain Offer, flash sale, nạp tích lũy, vé tháng | Tỷ lệ trả tiền, ARPU |
| Kéo người cũ về | Quà chào mừng trở lại | Số người quay lại |
| Điều tiết kinh tế | Event tiêu tài nguyên | Lượng tiền tệ tồn trong game |

**Thứ tự nên làm cho game mới:**

1. Điểm danh hằng ngày
2. Nhiệm vụ ngày/tuần
3. Gói tân thủ
4. Battle Pass
5. Event thu thập + leo hạng
6. Chain Offer và gói giới hạn thời gian

Ba mục đầu nên có khi ra mắt. Các mục sau thêm khi đã có người chơi và số liệu.

### 2.2 Ví dụ đã phân tích: Chain Offer "Hành Trình Nông Trại"

Người chơi trả tiền ô đầu (26.000đ), sau đó các ô miễn phí mở dần. Mục tiêu là biến người chưa nạp thành người nạp lần đầu.

| Kỹ thuật | Tác dụng |
| --- | --- |
| Giá vào cửa thấp | Giảm rào cản của lần nạp đầu |
| Quà "MIỄN PHÍ" nhưng khóa | Tạo cảm giác đang bị mất quà |
| Đường zigzag có mũi tên | Thôi thúc đi hết hành trình |
| Đồng hồ đếm ngược | Tạo áp lực quyết định |
| Trộn nhiều loại quà | Ai cũng thấy món mình đang thiếu |
| Quà lớn ở cuối | Kéo người chơi đi hết chuỗi |

### 2.3 Cách tính giá trị quà

1. Đặt tỷ giá ngọc trước, ví dụ 26.000đ = 100 ngọc, tức 1 ngọc = 260đ.
2. Quy mọi vật phẩm ra ngọc.
3. Cộng tổng giá trị quà rồi chia cho giá bán để ra độ hời.

**Ví dụ (tỷ giá và giá quy đổi là số giả định):**

| Ô | Nội dung | Giá trị (ngọc) |
| --- | --- | --- |
| 1 (trả phí) | 2 pack xanh lá (30) + 1 pack xanh dương (80) + 50 ngọc | 190 |
| 2 | 1 pack xám | 20 |
| 3 | 1 pack xanh lá | 30 |
| 4 | 20 vé × 3 | 60 |
| 5 | 20 ngọc | 20 |
| 6 | 75 đá tím × 2 | 150 |
| **Tổng** | | **470 ngọc ≈ 122.000đ** |

Trả 26.000đ, nhận khoảng 122.000đ: **hời khoảng 4,7 lần**.

**Độ hời tham khảo (ước tính chung, chưa có nguồn kiểm chứng):**

| Loại gói | Độ hời |
| --- | --- |
| Gói nạp thường | 1x |
| Gói ưu đãi | 2–4x |
| Gói nạp lần đầu, Chain Offer giá rẻ | 5–10x |
| Battle Pass | 8–15x |

**Lưu ý khi thiết kế:**

- Tính "ngân sách quà" mỗi ngày của người không nạp trước khi định nội dung gói.
- Hạn chế tặng tiền cao cấp miễn phí, ưu tiên tặng pack và vật phẩm.
- Gói càng đắt thì độ hời giảm dần, để gói rẻ hấp dẫn nhất với người mới.

### 2.4 Chỉ số cần biết

| Chỉ số | Ý nghĩa |
| --- | --- |
| D1 / D7 / D30 | Tỷ lệ người quay lại đúng ngày 1 / 7 / 30 sau khi cài |
| DAU / MAU | Số người chơi duy nhất trong ngày / tháng |
| Stickiness | DAU chia MAU; 20% là khoảng 6 ngày/tháng |
| ARPU | Doanh thu trung bình mỗi người chơi |
| LTV | Tổng doanh thu một người mang lại |
| CPI | Chi phí để có một lượt cài; cần LTV lớn hơn CPI |
| Churn | Tỷ lệ người bỏ game |

**Khi retention thấp, xem lại:**

- **D1:** tutorial, tốc độ load, 10 phút đầu, quảng cáo có đúng với game không
- **D7:** độ khó, độ đa dạng nội dung, mục tiêu ngắn hạn
- **D30:** mục tiêu dài hạn, event, guild, endgame

**Mức retention tham khảo (xấp xỉ, chưa có nguồn, khác nhau theo thể loại):**

| Mức | D1 | D7 | D30 |
| --- | --- | --- | --- |
| Yếu | dưới 25% | dưới 7% | dưới 2% |
| Trung bình | 30–35% | 10–12% | 3–5% |
| Tốt | 40%+ | 15–20%+ | 6–10%+ |

**Cohort:** so sánh các nhóm cài game cùng thời điểm. DAU tăng có thể chỉ vì chạy nhiều quảng cáo hơn.

**Funnel:** tìm bước người chơi rơi nhiều nhất, tính cả tỷ lệ lẫn số người bị mất.

### 2.5 Viết spec tính năng

1. Tóm tắt
2. Vấn đề và bằng chứng
3. Mục tiêu: 1 chỉ số chính, vài chỉ số phụ, chỉ số bảo vệ
4. Người chơi mục tiêu
5. Mô tả: user flow, wireframe, quy tắc và con số, trường hợp đặc biệt
6. Ngoài phạm vi
7. Tracking
8. Danh sách asset
9. Rủi ro và câu hỏi mở
10. Kế hoạch ra mắt

Lỗi hay gặp: không có chỉ số, mô tả mơ hồ ("thưởng hấp dẫn"), thiếu trường hợp đặc biệt, phạm vi phình to.

### 2.6 A/B test

- Viết giả thuyết: "Nếu [thay đổi] thì [chỉ số] sẽ [tăng/giảm X] vì [lý do]."
- Mỗi lần chỉ đổi một biến, thường chia 50/50.
- Tính cỡ mẫu trước, chạy ít nhất trọn 1–2 tuần.
- Không dừng sớm chỉ vì thấy kết quả đẹp.

### 2.7 Bàn giao animation từ Spine cho dev

- Bộ file cơ bản: `.png`, `.atlas.txt`, `.skel.bytes`.
- Thống nhất tên animation: `idle`, `move`, `attack`, `die`. Đã từng gặp lỗi gõ nhầm `dile` thay cho `idle`.
- Animation đánh cần có event `attack` đúng lúc ra đòn hoặc đạn rời tay.
- Đặt tên file theo nhân vật, tránh tên chung như `skeleton`.
- Kiểm tra bone thừa và animation trùng nhau trước khi gửi.
- Kiểm tra phiên bản Spine khớp với spine-unity trong project.

---

## Phần 3. Phân tích game khác

### 3.1 Harvest King: Farm TD Strategy

**Trạng thái: đã thắng 10 level (27/12/2026).** Mục này là bản tóm tắt. Bản đầy đủ:

- `harvest-king-nhan-vat.html`: xem hình, GIF, chỉ số, kỹ năng của hero và quân địch (mở bằng trình duyệt)
- `harvest-king-ghi-chep.md`: hồ sơ chi tiết mọi bảng
- `harvest-king-chi-so-v2.xlsx`: bảng tính, có hình nhân vật
- `harvest-king-media`: hình và GIF gốc

#### Tổng quan

| Mục | Nội dung |
| --- | --- |
| Nhà phát hành | Homa, Semruk Games |
| Thể loại | Merge + thủ thành, hero là rau củ quả |
| Play Store | 4,7 sao, hơn 1 triệu lượt tải, 16+ |
| Hero | 29: 4 Common, 4 Uncommon, 5 Rare, 6 Epic, 8 Legendary, 2 Mythical |
| Bàn chơi | Ruộng tròn, 8 ô (level 1), 16 ô (level 2), 24 ô (level 3) |
| Vào trận | Tốn 3 năng lượng, tối đa 30 |

#### Core loop

1. Mua cây trong shop, đặt lên ruộng, ghép cây giống nhau để lên cấp
2. Vòi tưới quay tưới nước; cây đủ nước thì sinh hero đi đánh quái
3. Diệt quái nhận xu, dùng xu reroll shop và mở ô đất
4. Đợt cuối là boss, thắng nhận seed pack
5. Mở pack lấy thẻ hero và Seed Token để nâng cấp hero

#### Chỉ số 29 hero (thẻ cấp 1)

| Hero | Độ hiếm | Vai trò | Class | Power | ATK | Tốc đánh/giây | HP | Kỹ năng |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Boomato | Common | Damage | Burster | 109 | 10 | 0,50 | 20 | Nổ khi bị hạ, gây 10 sát thương cho quái gần đó |
| Popcorn | Common | Damage | Gunner | 94 | 15 | 0,33 | 20 | Bắn loạt bỏng ngô nổ, gây 15 sát thương trong vùng |
| Pumpuddle | Common | Support | Debuffer | 83 | 12 | 0,50 | 20 | Ném bí ngô nổ, gây 8 sát thương và để lại vũng làm chậm 4 giây |
| Choppear | Common | Damage | Brawler | 108 | 15 | 0,50 | 60 | Xoay rìu, gây 30 sát thương và đẩy lùi quái gần đó |
| Broc Hood | Uncommon | Damage | Sniper | 95 | 10 | 0,33 | 10 | Bắn mũi tên lớn nổ khi trúng, gây 5 sát thương trong vùng (đọc ở cấp 2) |
| Axeplant | Uncommon | Tank | Brawler | 136 | 20 | 0,33 | 80 | Xoay rìu, gây 30 sát thương và làm choáng quái gần đó |
| Kiwrench | Uncommon | Tank | Brawler | 140 | 15 | 0,50 | 80 | Vung cờ lê vòng rộng, gây 35 sát thương và đẩy lùi quái gần đó |
| Radditor | Uncommon | Damage | Burster | 125 | 20 | 0,50 | 25 | Đánh nhanh 3 lần liên tiếp, mỗi lần 20 sát thương |
| Carrotus | Rare | Damage | Brawler | 200 | 20 | 0,50 | 30 | Lao vào quái gần nhất, gây 20 sát thương và đẩy lùi |
| Lemurai | Rare | Damage | Brawler | 121 | 16 | 1,00 | 45 | Chém liên tục, 4 sát thương mỗi 0,25 giây trong 1,5 giây |
| Chili Mage | Rare | Damage | Pyro | 152 | 8 | 0,50 | 22 | Phép cay, thiêu đốt 4 sát thương trong 4 giây lên mục tiêu và quái gần đó |
| Spore Doctor | Rare | Support | Debuffer | 174 | 15 | 0,50 | 30 | Ném lọ độc, gây 30 sát thương và gây độc trong vùng |
| General S. Potato | Rare | Tank | Gunner | 160 | 15 | 0,50 | 100 | Bắn đạn pháo lớn, gây 20 sát thương và đẩy lùi quái trên đường bay |
| Wathormelon | Epic | Tank | Guardian | 400 | 25 | 0,50 | 125 | Giơ búa gọi sét, gây 20 sát thương trong vùng |
| Pitshot | Epic | Damage | Tactical | 447 | 30 | 0,25 | 40 | Bắn hột bơ nảy giữa các quái, gây 35 sát thương và đẩy lùi |
| Garlicure | Epic | Support | Medic | 379 | 15 | 0,33 | 40 | Đòn thường gây độc; mở sách hồi máu đồng đội trong vùng (game hiện mức hồi là 0 ở cấp 1) |
| Asparagun | Epic | Damage | Sniper | 400 | 40 | 0,20 | 20 | Bắn tỉa nóng, gây 20 sát thương thiêu đốt trong 4 giây và đẩy lùi quái trúng đạn |
| Sunflamer | Epic | Damage | Pyro | 400 | 30 | 0,33 | 30 | Phun lửa mặt trời, gây 20 sát thương và thiêu đốt 4 giây |
| Mangovic | Epic | Damage | Tactical | 303 | 40 | 0,33 | 30 | Đánh 3 bóng tennis bay cong, gây 5 sát thương và đẩy lùi |
| Frostberry | Legendary | Support | Debuffer | 755 | 5 | 0,33 | 30 | Nổ băng, đóng băng quái trong vùng 15 giây |
| Ironut | Legendary | Tank | Guardian | 1000 | 0 | 0,50 | 10 | Khiên hấp thụ mọi sát thương; khi khiên vỡ thì nhảy dậm đất, gây 20 sát thương quanh đó |
| Boomerban | Legendary | Damage | Tactical | 941 | 50 | 0,25 | 30 | Ném boomerang bay đi và quay về, gây 45 sát thương cho quái trên cả hai lượt |
| Minedrake | Legendary | Tank | Burster | 1496 | 0 | 0,50 | 150 | Chui xuống đất nằm chờ; quái giẫm phải thì nổ 150 sát thương quanh đó |
| Fury | Legendary | Damage | Gunner | 868 | 40 | 0,33 | 40 | Xả đạn hình nón phía trước, gây 30 sát thương theo thời gian |
| PineStar | Legendary | Damage | Pyro | 1197 | 40 | 0,50 | 50 | Bắn laser âm nhạc quét qua quái, gây 150 sát thương và thiêu đốt |
| Duriantor | Legendary | Tank | Brawler | 919 | 30 | 0,50 | 120 | Tung kiếm rồi cắm xuống đất, gây 40 sát thương trong vùng |
| Leaky Balboa | Legendary | Damage | Burster | 919 | 50 | 0,50 | 80 | Đấm liên hoàn 40 sát thương, kết bằng cú đấm trái chí mạng |
| Artiknight | Mythical | Tank | Brawler | 1264 | 32 | 0,50 | 150 | Xoay cánh giáp 1,25 giây, mỗi đòn 12 sát thương và làm choáng quái gần đó |
| Stariken | Mythical | Damage | Gunner | 1647 | 40 | 0,50 | 50 | Xoay người bắn 3 phi tiêu, mỗi mục tiêu trúng chịu 45 sát thương |

#### Quân địch và boss đã gặp (tên tạm)

| Hình | Tên | Thế giới | Loại | Kỹ năng |
| --- | --- | --- | --- | --- |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_1_nong_dan_cam_chia/avatar.png" width="70"> | Nông dân cầm chĩa | 1. Nông trại | Thường | Đi bộ tới, đâm chĩa cận chiến. Hay đi thành hàng 3 |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_3_nguoi_cam_sung/avatar.png" width="70"> | Người cầm súng | 1. Nông trại | Thường | Dừng ở xa, bắn từng viên đạn |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_4_nguoi_cam_luoi_hai/avatar.png" width="70"> | Người cầm lưỡi hái | 1. Nông trại | Thường, trâu máu | Chém ngang trúng nhiều hero một lần |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_6_nguoi_doi_xo_nem_bom/avatar.png" width="70"> | Người đội xô ném bom | 1. Nông trại | Thường | Đứng sau ném bom xanh, nổ thành vùng lửa |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_2_may_cay/avatar.png" width="70"> | Máy cày | 1. Nông trại | Boss | Tiến thẳng, quật dàn cào trúng cả hàng hero |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_5_xe_tai_cho_thuoc_no/avatar.png" width="70"> | Xe tải chở thuốc nổ | 1. Nông trại | Boss | Mỗi lượt tung 5–6 thỏi thuốc nổ, rơi rải rác rồi nổ. Có nông dân đi kèm |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_7_nong_dan_khong_lo/avatar.png" width="70"> | Nông dân khổng lồ | 1. Nông trại | Boss | Đập chùy gây sát thương vùng, phun lửa từ ống pháo |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_1_dau_bep_noi_sup/avatar.png" width="70"> | Đầu bếp nồi súp | 2. Nhà bếp | Thường | Đập muôi cận chiến. **Khi chết, nồi phồng lên rồi nổ** trúng hero đứng gần |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_2_phu_bep_cam_dao/avatar.png" width="70"> | Phụ bếp cầm dao | 2. Nhà bếp | Thường | Chạy tới chém đòn mạnh, máu thấp |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_4_bep_truong_cam_chao/avatar.png" width="70"> | Bếp trưởng cầm chảo | 2. Nhà bếp | Thường, trâu máu | Đập chảo, **làm choáng hero** (vòng sao trên đầu) |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_3_nguoi_ban_trung/avatar.png" width="70"> | Người bán trứng | 2. Nhà bếp | Hỗ trợ, đánh xa | Ném trứng từ xa. **Ném trứng cho đồng đội để hồi máu** (số màu xanh) |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_7_dau_bep_cay_can_bot/avatar.png" width="70"> | Đầu bếp cây cán bột | 2. Nhà bếp | Thường, trâu máu | Quật ngang trúng nhiều hero một lần |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_5_ga/avatar.png" width="70"> | Gà | 2. Nhà bếp | Lính của boss | Đi cùng xe tăng trứng, chạy nhanh, mổ cận chiến |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_6_xe_tang_trung/avatar.png" width="70"> | Xe tăng trứng | 2. Nhà bếp | Boss | Bắn trứng nổ vùng, có gà chạy theo hai bên |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_8_robot_noi_sup/avatar.png" width="70"> | Robot nồi súp | 2. Nhà bếp | Boss | Xoay dao chém cả vòng quanh người. Nổ lớn khi chết |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_1_ca_chua_thoi/avatar.png" width="70"> | Cà chua thối | 3. Cà chua thối | Thường | Đập xương. **Khi chết phồng to rồi nổ**, giống hệt Boomato của mình |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_2_bong_cai_thoi/avatar.png" width="70"> | Bông cải thối | 3. Cà chua thối | Thường, đánh xa | Bắn cung từ xa, giống Broc Hood |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_4_ca_rot_thoi/avatar.png" width="70"> | Cà rốt thối | 3. Cà chua thối | Thường | Lao tới chém đòn rất đau, giống Carrotus |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_3_cu_thoi_cam_gay/avatar.png" width="70"> | Củ thối cầm gậy | 3. Cà chua thối | Thường, trâu máu | Đi đầu chịu đòn, quật gậy cận chiến |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_5_dua_hau_thoi/avatar.png" width="70"> | Dưa hấu thối | 3. Cà chua thối | Boss | Nhảy tới, giáng búa nứt đất, trúng cả vùng. Là bản xác sống của Wathormelon |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_6_ca_tim_khong_lo/avatar.png" width="70"> | Cà tím khổng lồ | 3. Cà chua thối | Boss | Nhảy từng bước, đập chùy trúng cả vùng |

#### Người chơi khen và chê

- **Khen:** cuốn, rau củ dễ thương, thích sưu tầm hero, nhiều chế độ.
- **Chê:** quảng cáo nhiều, độ khó tăng đột ngột, đối thủ PvP giống bot, nhiệm vụ yêu cầu chế độ chưa ra mắt làm kẹt quà ngày/tuần.

#### Bài học cho fish-king

Nhận định từ 10 level đã chơi và dữ liệu web.

- **Tái dùng hero làm quái:** quái thế giới 3 là hero đổi màu, thêm vết khâu và xương, giữ nguyên kỹ năng. fish-king có thể làm "cá ma" từ hero11, hero21, dùng lại rig Spine.
- **Đổi vũ khí theo cấp ghép** (gỗ, bạc, vàng): chỉ cần đổi attachment, không vẽ nhân vật mới.
- **Mỗi thế giới 4–5 quái thường và 2–3 boss** là đủ cho 3–6 level.
- **Quái có việc riêng:** con hồi máu cho đồng đội, con nổ khi chết, con làm choáng.
- **Cứ 1–2 level mở một thứ mới:** perk (4), búa (5), thế giới mới (7), xẻng (9), ô vàng (10).
- **Mỗi hero có một nét riêng dễ nhớ** (xoài đánh tennis), vừa là kỹ năng, vừa làm được event ra mắt.
- **Chain Offer Farm Journey** cho nhận miễn phí 2 ô đầu rồi mới tới ô 26.000đ. Khác bản ở mục 2.2 là trả tiền ngay ô đầu.
- **Nên tránh:** nút reroll tự đổi từ xu sang gem ở cùng vị trí; chuỗi quảng cáo và popup sau mỗi trận từ level 8; nhiệm vụ cần chế độ chưa ra mắt.

#### Còn phải làm

- [ ] GIF đánh và kỹ năng của 21 hero chưa sở hữu; GIF kỹ năng của Kiwrench, Chili Mage
- [ ] Tầm đánh và lượng nước của 25 hero còn lại (chỉ hiện khi dùng trong trận)
- [ ] Farm (level 14), Modes (level 15), Runes
- [ ] Giá Veggie Pass, giá các gói Seed Token lớn, phần đầu bảng tỷ lệ Epic và Legendary pack

#### Nguồn

- [App Store Mỹ](https://apps.apple.com/us/app/id6752251959) · [App Store VN](https://apps.apple.com/vn/app/id6752251959)
- [Google Play](https://play.google.com/store/apps/details?id=com.semruk.harvestking&hl=en)
- [Review App Store](https://apps.apple.com/us/app/6752251959?see-all=reviews&platform=iphone)
- [Chrome-Stats](https://chrome-stats.com/d/id6752251959) · [GameBrain](https://gamebrain.co/game/harvest-king-farm-td-strategy)
- [BlueStacks](https://www.bluestacks.com/apps/puzzle/harvest-king-farm-td-strategy-on-pc.html)
- Wiki fan (không mở được, mới thấy tên trang): [Boomato](https://harvest-king-mobile-game.fandom.com/wiki/Boomato), [Carrotus](https://harvest-king-mobile-game.fandom.com/wiki/Carrotus)

---

### 3.2 Mẫu cho game tiếp theo

Sao chép mẫu này cho mỗi game.

### Tên game: ...

| Mục | Nội dung |
| --- | --- |
| Thể loại | |
| Ngày chơi, phiên bản | |
| Core loop | |
| Tiền tệ | |
| Cách nâng cấp nhân vật | |

**Chỉ số nhân vật**

| Nhân vật | Độ hiếm | Class/hệ | Cấp | HP | ATK | DEF | Tốc độ | Nguồn |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | |

**Đặc điểm nhân vật**

| Nhân vật | Vai trò | Kỹ năng | Điểm mạnh | Điểm yếu | Nét tạo hình |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

**Event và gói nạp**

| Tên | Loại | Mục tiêu | Giá | Quà | Độ hời |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

**Bài học cho fish-king**

- Nên học:
- Không nên làm theo:
- Ý tưởng thử nghiệm:
