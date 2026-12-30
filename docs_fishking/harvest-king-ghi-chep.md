# Harvest King: hồ sơ chi tiết hero, quân địch và chức năng

Chơi từ 26/12 đến 27/12/2026 trên LDPlayer, tài khoản mới, **đã thắng 10 level**. Số liệu đọc trực tiếp trong game, hình và GIF cắt từ video tự quay.

- Xem GIF dễ nhất: mở `harvest-king-nhan-vat.html` bằng trình duyệt.
- Bảng tính: `harvest-king-chi-so-v2.xlsx`.
- Hình và GIF gốc: thư mục `harvest-king-media`.

**Mục lục:** 1. Tiến độ · 2. Hero · 3. Quân địch · 4. Perk và vòi tưới · 5. Chức năng · 6. Nhiệm vụ và quà · 7. Shop · 8. Luật chơi · 9. Bài học cho fish-king · 10. Phần còn thiếu

## 1. Tiến độ 10 level

| Level | Số đợt | Thế giới | Boss | Pack thưởng | Có gì mới | MVP |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 4 | Nông trại | Máy cày (đợt 4) | Common | Đặt cây, ghép, reroll, vòi tưới phụ | – |
| 2 | 5 | Nông trại | Xe tải thuốc nổ (đợt 5) | Uncommon | Ruộng 2 vòng, ô khóa | – |
| 3 | 7 | Nông trại | – | Uncommon | Ruộng 3 vòng, 24 ô; x2 miễn phí 3 phút | – |
| 4 | 10 | Nông trại phủ tuyết | Xe tải (đợt 5), máy cày (đợt 10) | Uncommon | Thanh XP và perk; mở Tasks | Axeplant |
| 5 | 10 | Nông trại phủ tuyết | Máy cày (đợt 5), nông dân khổng lồ (đợt 10) | Uncommon | Búa phá ô; mở Daily Gifts, Artifact | Broc Hood |
| 6 | 10 | Nông trại phủ tuyết | Nông dân khổng lồ (đợt 5), xe tải (đợt 10) | Rare | Không có gì mới, dùng lại boss cũ | Boomato |
| 7 | 10 | Nhà bếp | Xe tăng trứng (đợt 5), robot nồi súp (đợt 10) | Không ghi tên | Thế giới 2, bộ quái mới hoàn toàn | Boomato |
| 8 | 10 | Nhà bếp | Xe tăng trứng (đợt 5), robot và xe tăng cùng lúc (đợt 10) | Không ghi tên | Bắt đầu có quảng cáo ép xem giữa các level; ưu đãi Farm Journey | Popcorn |
| 9 | 15 | Nhà bếp | Đợt 5, 10, 15 (chưa có hình rõ) | Epic | Nhãn HARD; công cụ xẻng dời cây | Popcorn |
| 10 | 10 | Cà chua thối (nghĩa địa) | Dưa hấu thối (đợt 5), cà tím khổng lồ (đợt 10) | Không ghi tên | Thế giới 3, ô vàng (Gold Blocker) | Popcorn |

Mỗi level 4–8 mất khoảng 9–14 phút; level 9 dài nhất, khoảng 19 phút. Bật x2 thì mỗi đợt còn khoảng 13–15 giây thay vì 28–32 giây.

## 2. Hero (29 con)

### 2.1 Bảng chỉ số ở thẻ cấp 1

Mỗi hero có thư mục riêng `harvest-king-media/hero_theo_do_hiem/hero_<độ hiếm>_<thứ tự>_<tên>`, gồm `idle.gif`, `move.gif`, `attack.gif`, `skill.gif`, `die.gif` (có cái nào thì có file đó), `avatar.png`, `buff_pattern.png`, `chi_so.md`. Độ hiếm: 1 Common, 2 Uncommon, 3 Rare, 4 Epic, 5 Legendary, 6 Mythical.

DPS = ATK × tốc đánh, là số tính thêm, chưa gồm kỹ năng. Trong hình Buff Pattern: ô xanh lá là vị trí của cây, ô tím là các ô được tăng 1 cấp khi ghép cây đó.

| Mã | Hình | Hero | Độ hiếm | Vai trò | Class | Power | ATK | Tốc đánh/giây | HP | DPS | Buff Pattern | Số ô buff |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hero_1_1_boomato | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_1_boomato/idle.gif" width="120"> | **Boomato**<br>Cà chua, cầm cọc gỗ | Common | Damage | Burster | 109 | 10 | 0,50 | 20 | 5,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_1_boomato/buff_pattern.png" width="70"> | 2 |
| hero_1_2_popcorn | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_2_popcorn/idle.gif" width="120"> | **Popcorn**<br>Bắp ngô, vác súng ống | Common | Damage | Gunner | 94 | 15 | 0,33 | 20 | 5,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_2_popcorn/buff_pattern.png" width="70"> | 2 |
| hero_1_3_pumpuddle | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_3_pumpuddle/idle.gif" width="120"> | **Pumpuddle**<br>Bí ngô, cầm chổi | Common | Support | Debuffer | 83 | 12 | 0,50 | 20 | 6,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_3_pumpuddle/buff_pattern.png" width="70"> | 2 |
| hero_1_4_choppear | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_4_choppear/idle.gif" width="120"> | **Choppear**<br>Quả lê, cầm rìu | Common | Damage | Brawler | 108 | 15 | 0,50 | 60 | 7,5 | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_4_choppear/buff_pattern.png" width="70"> | 2 |
| hero_2_1_broc_hood | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_1_broc_hood/idle.gif" width="120"> | **Broc Hood**<br>Bông cải xanh, bắn cung | Uncommon | Damage | Sniper | 95 | 10 | 0,33 | 10 | 3,3 | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_1_broc_hood/buff_pattern.png" width="70"> | 2 |
| hero_2_2_axeplant | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_2_axeplant/idle.gif" width="120"> | **Axeplant**<br>Cà tím, cầm rìu | Uncommon | Tank | Brawler | 136 | 20 | 0,33 | 80 | 6,6 | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_2_axeplant/buff_pattern.png" width="70"> | 2 |
| hero_2_3_kiwrench | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_3_kiwrench/idle.gif" width="120"> | **Kiwrench**<br>Kiwi, cầm cờ lê | Uncommon | Tank | Brawler | 140 | 15 | 0,50 | 80 | 7,5 | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_3_kiwrench/buff_pattern.png" width="70"> | 2 |
| hero_2_4_radditor | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_4_radditor/idle.gif" width="120"> | **Radditor**<br>Củ dền tím, cầm bình xịt | Uncommon | Damage | Burster | 125 | 20 | 0,50 | 25 | 10,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_4_radditor/buff_pattern.png" width="70"> | 2 |
| hero_3_1_carrotus | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_1_carrotus/idle.gif" width="120"> | **Carrotus**<br>Cà rốt đeo bịt mắt, cầm kiếm | Rare | Damage | Brawler | 200 | 20 | 0,50 | 30 | 10,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_1_carrotus/buff_pattern.png" width="70"> | 3 |
| hero_3_2_lemurai | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_2_lemurai/idle.gif" width="120"> | **Lemurai**<br>Quả chanh vàng, samurai | Rare | Damage | Brawler | 121 | 16 | 1,00 | 45 | 16,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_2_lemurai/buff_pattern.png" width="70"> | 3 |
| hero_3_3_chili_mage | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_3_chili_mage/idle.gif" width="120"> | **Chili Mage**<br>Ớt đỏ, pháp sư lửa | Rare | Damage | Pyro | 152 | 8 | 0,50 | 22 | 4,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_3_chili_mage/buff_pattern.png" width="70"> | 3 |
| hero_3_4_spore_doctor | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_4_spore_doctor/idle.gif" width="120"> | **Spore Doctor**<br>Nấm đỏ, cầm dao và lọ độc | Rare | Support | Debuffer | 174 | 15 | 0,50 | 30 | 7,5 | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_4_spore_doctor/buff_pattern.png" width="70"> | 3 |
| hero_3_5_general_s_potato | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_5_general_s_potato/idle.gif" width="120"> | **General S. Potato**<br>Khoai tây, vác pháo | Rare | Tank | Gunner | 160 | 15 | 0,50 | 100 | 7,5 | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_5_general_s_potato/buff_pattern.png" width="70"> | 3 |
| hero_4_1_wathormelon | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_1_wathormelon/idle.gif" width="120"> | **Wathormelon**<br>Dưa hấu có ria, cầm búa | Epic | Tank | Guardian | 400 | 25 | 0,50 | 125 | 12,5 | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_1_wathormelon/buff_pattern.png" width="70"> | 4 |
| hero_4_2_pitshot | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_2_pitshot/idle.gif" width="120"> | **Pitshot**<br>Quả bơ, đeo băng trán | Epic | Damage | Tactical | 447 | 30 | 0,25 | 40 | 7,5 | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_2_pitshot/buff_pattern.png" width="70"> | 4 |
| hero_4_3_garlicure | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_3_garlicure/idle.gif" width="120"> | **Garlicure**<br>Củ tỏi, thầy thuốc | Epic | Support | Medic | 379 | 15 | 0,33 | 40 | 5,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_3_garlicure/buff_pattern.png" width="70"> | 4 |
| hero_4_4_asparagun | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_4_asparagun/idle.gif" width="120"> | **Asparagun**<br>Măng tây, cầm súng trường | Epic | Damage | Sniper | 400 | 40 | 0,20 | 20 | 8,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_4_asparagun/buff_pattern.png" width="70"> | 4 |
| hero_4_5_sunflamer | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_5_sunflamer/idle.gif" width="120"> | **Sunflamer**<br>Hoa hướng dương, súng phun lửa | Epic | Damage | Pyro | 400 | 30 | 0,33 | 30 | 9,9 | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_5_sunflamer/buff_pattern.png" width="70"> | 4 |
| hero_4_6_mangovic | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_6_mangovic/idle.gif" width="120"> | **Mangovic**<br>Quả xoài, chơi tennis | Epic | Damage | Tactical | 303 | 40 | 0,33 | 30 | 13,2 | <img src="harvest-king-media/hero_theo_do_hiem/hero_4_6_mangovic/buff_pattern.png" width="70"> | 4 |
| hero_5_1_frostberry | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_1_frostberry/idle.gif" width="120"> | **Frostberry**<br>Việt quất, vác súng băng | Legendary | Support | Debuffer | 755 | 5 | 0,33 | 30 | 1,7 | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_1_frostberry/buff_pattern.png" width="70"> | 5 |
| hero_5_2_ironut | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_2_ironut/idle.gif" width="120"> | **Ironut**<br>Quả dừa, có khiên | Legendary | Tank | Guardian | 1.000 | 0 | 0,50 | 10 | 0,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_2_ironut/buff_pattern.png" width="70"> | 5 |
| hero_5_3_boomerban | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_3_boomerban/idle.gif" width="120"> | **Boomerban**<br>Quả chuối, cầm boomerang | Legendary | Damage | Tactical | 941 | 50 | 0,25 | 30 | 12,5 | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_3_boomerban/buff_pattern.png" width="70"> | 4 |
| hero_5_4_minedrake | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_4_minedrake/idle.gif" width="120"> | **Minedrake**<br>Củ rễ có lá, tự chôn làm mìn | Legendary | Tank | Burster | 1.496 | 0 | 0,50 | 150 | 0,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_4_minedrake/buff_pattern.png" width="70"> | 5 |
| hero_5_5_fury | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_5_fury/idle.gif" width="120"> | **Fury**<br>Thanh long đeo kính, cầm súng lục | Legendary | Damage | Gunner | 868 | 40 | 0,33 | 40 | 13,2 | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_5_fury/buff_pattern.png" width="70"> | 5 |
| hero_5_6_pinestar | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_6_pinestar/idle.gif" width="120"> | **PineStar**<br>Quả dứa, chơi guitar điện | Legendary | Damage | Pyro | 1.197 | 40 | 0,50 | 50 | 20,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_6_pinestar/buff_pattern.png" width="70"> | 5 |
| hero_5_7_duriantor | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_7_duriantor/idle.gif" width="120"> | **Duriantor**<br>Sầu riêng, cầm kiếm lớn | Legendary | Tank | Brawler | 919 | 30 | 0,50 | 120 | 15,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_7_duriantor/buff_pattern.png" width="70"> | 6 |
| hero_5_8_leaky_balboa | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_8_leaky_balboa/idle.gif" width="120"> | **Leaky Balboa**<br>Tỏi tây, đeo găng đấm bốc | Legendary | Damage | Burster | 919 | 50 | 0,50 | 80 | 25,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_5_8_leaky_balboa/buff_pattern.png" width="70"> | 5 |
| hero_6_1_artiknight | <img src="harvest-king-media/hero_theo_do_hiem/hero_6_1_artiknight/idle.gif" width="120"> | **Artiknight**<br>Atiso, mặc giáp cầm khiên | Mythical | Tank | Brawler | 1.264 | 32 | 0,50 | 150 | 16,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_6_1_artiknight/buff_pattern.png" width="70"> | 6 |
| hero_6_2_stariken | <img src="harvest-king-media/hero_theo_do_hiem/hero_6_2_stariken/idle.gif" width="120"> | **Stariken**<br>Khế, ném phi tiêu | Mythical | Damage | Gunner | 1.647 | 40 | 0,50 | 50 | 20,0 | <img src="harvest-king-media/hero_theo_do_hiem/hero_6_2_stariken/buff_pattern.png" width="70"> | 4 |

### 2.2 Kỹ năng của 29 hero

Mô tả và sát thương ở thẻ cấp 1, trừ khi ghi khác.

| Mã | Hero | GIF kỹ năng | Mở ở cấp | Sát thương | Thời gian, số đòn | Hiệu ứng | Phạm vi | Mô tả |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hero_1_1_boomato | **Boomato**<br>Ketchup | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_1_boomato/skill.gif" width="150"> | 1 | 10 | Khi bị hạ | – | Quái gần đó | Nổ khi bị hạ, gây 10 sát thương cho quái gần đó |
| hero_1_2_popcorn | **Popcorn**<br>Pop-Pop | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_2_popcorn/skill.gif" width="150"> | 3 | 15 (cấp 3: 20) | Bắn loạt | – | Trong vùng | Bắn loạt bỏng ngô nổ, gây 15 sát thương trong vùng |
| hero_1_3_pumpuddle | **Pumpuddle**<br>Rotten Pumpkin | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_3_pumpuddle/skill.gif" width="150"> | 3 | 8 (cấp 3: 11) | Vũng tồn tại 4 giây | Làm chậm | Trong vùng | Ném bí ngô nổ, gây 8 sát thương và để lại vũng làm chậm 4 giây |
| hero_1_4_choppear | **Choppear** | – | 3 | 30 | – | Đẩy lùi | Quái gần đó | Xoay rìu, gây 30 sát thương và đẩy lùi quái gần đó |
| hero_2_1_broc_hood | **Broc Hood**<br>Green Arrow | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_1_broc_hood/skill.gif" width="150"> | 3 | 5 ở cấp 2 (cấp 3: 6) | 1 mũi tên | – | Trong vùng nổ | Bắn mũi tên lớn nổ khi trúng, gây 5 sát thương trong vùng (đọc ở cấp 2) |
| hero_2_2_axeplant | **Axeplant**<br>Veggie Freeze | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_2_axeplant/skill.gif" width="150"> | 3 | 30 (cấp 3: 40) | – | Choáng | Quái gần đó | Xoay rìu, gây 30 sát thương và làm choáng quái gần đó |
| hero_2_3_kiwrench | **Kiwrench** | – | 3 | 35 | – | Đẩy lùi | Vòng rộng quanh người | Vung cờ lê vòng rộng, gây 35 sát thương và đẩy lùi quái gần đó |
| hero_2_4_radditor | **Radditor** | – | 3 | 20 mỗi đòn | 3 đòn liên tiếp | – | – | Đánh nhanh 3 lần liên tiếp, mỗi lần 20 sát thương |
| hero_3_1_carrotus | **Carrotus**<br>Carrot Dash | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_1_carrotus/skill.gif" width="150"> | 3 | 20 (cấp 3: 27) | – | Đẩy lùi | Quái gần nhất | Lao vào quái gần nhất, gây 20 sát thương và đẩy lùi |
| hero_3_2_lemurai | **Lemurai** | – | 3 | 4 mỗi 0,25 giây | 1,5 giây | – | – | Chém liên tục, 4 sát thương mỗi 0,25 giây trong 1,5 giây |
| hero_3_3_chili_mage | **Chili Mage** | – | 3 | 4 | 4 giây | Thiêu đốt | Mục tiêu và quái gần đó | Phép cay, thiêu đốt 4 sát thương trong 4 giây lên mục tiêu và quái gần đó |
| hero_3_4_spore_doctor | **Spore Doctor** | – | 3 | 30 | – | Độc | Trong vùng | Ném lọ độc, gây 30 sát thương và gây độc trong vùng |
| hero_3_5_general_s_potato | **General S. Potato** | – | 3 | 20 | 1 đạn pháo | Đẩy lùi | Quái trên đường bay | Bắn đạn pháo lớn, gây 20 sát thương và đẩy lùi quái trên đường bay |
| hero_4_1_wathormelon | **Wathormelon** | – | 3 | 20 | – | – | Trong vùng | Giơ búa gọi sét, gây 20 sát thương trong vùng |
| hero_4_2_pitshot | **Pitshot** | – | 3 | 35 | Đạn nảy | Đẩy lùi | Nảy giữa các quái | Bắn hột bơ nảy giữa các quái, gây 35 sát thương và đẩy lùi |
| hero_4_3_garlicure | **Garlicure** | – | 3 | Không, hồi máu | – | Hồi máu (game ghi 0 ở cấp 1) | Đồng đội trong vùng | Đòn thường gây độc; mở sách hồi máu đồng đội trong vùng (game hiện mức hồi là 0 ở cấp 1) |
| hero_4_4_asparagun | **Asparagun** | – | 3 | 20 | 4 giây | Thiêu đốt, đẩy lùi | Quái trúng đạn | Bắn tỉa nóng, gây 20 sát thương thiêu đốt trong 4 giây và đẩy lùi quái trúng đạn |
| hero_4_5_sunflamer | **Sunflamer** | – | 3 | 20 | 4 giây | Thiêu đốt | – | Phun lửa mặt trời, gây 20 sát thương và thiêu đốt 4 giây |
| hero_4_6_mangovic | **Mangovic** | – | 3 | 5 | 3 bóng | Đẩy lùi | Bóng bay cong | Đánh 3 bóng tennis bay cong, gây 5 sát thương và đẩy lùi |
| hero_5_1_frostberry | **Frostberry** | – | 3 | – | 15 giây | Đóng băng | Trong vùng | Nổ băng, đóng băng quái trong vùng 15 giây |
| hero_5_2_ironut | **Ironut** | – | 1 | 20 | Khi khiên vỡ | Khiên hấp thụ mọi sát thương | Quanh người | Khiên hấp thụ mọi sát thương; khi khiên vỡ thì nhảy dậm đất, gây 20 sát thương quanh đó |
| hero_5_3_boomerban | **Boomerban** | – | 3 | 45 | 2 lượt đi và về | – | Quái trên cả hai lượt | Ném boomerang bay đi và quay về, gây 45 sát thương cho quái trên cả hai lượt |
| hero_5_4_minedrake | **Minedrake** | – | 1 | 150 | Khi quái giẫm phải | – | Quanh người | Chui xuống đất nằm chờ; quái giẫm phải thì nổ 150 sát thương quanh đó |
| hero_5_5_fury | **Fury** | – | 3 | 30 | Gây dần theo thời gian | – | Hình nón phía trước | Xả đạn hình nón phía trước, gây 30 sát thương theo thời gian |
| hero_5_6_pinestar | **PineStar** | – | 3 | 150 | Tia quét | Thiêu đốt | Quái bị tia quét qua | Bắn laser âm nhạc quét qua quái, gây 150 sát thương và thiêu đốt |
| hero_5_7_duriantor | **Duriantor** | – | 3 | 40 | – | – | Trong vùng | Tung kiếm rồi cắm xuống đất, gây 40 sát thương trong vùng |
| hero_5_8_leaky_balboa | **Leaky Balboa** | – | 3 | 40 | Đấm liên hoàn | Đòn cuối chí mạng | – | Đấm liên hoàn 40 sát thương, kết bằng cú đấm trái chí mạng |
| hero_6_1_artiknight | **Artiknight** | – | 3 | 12 mỗi đòn | 1,25 giây | Choáng | Quái gần đó | Xoay cánh giáp 1,25 giây, mỗi đòn 12 sát thương và làm choáng quái gần đó |
| hero_6_2_stariken | **Stariken** | – | 3 | 45 | 3 phi tiêu | – | Mỗi mục tiêu trúng | Xoay người bắn 3 phi tiêu, mỗi mục tiêu trúng chịu 45 sát thương |

### 2.3 Kỹ năng quan sát trong trận (8 hero đã dùng)

| Hero | Tên kỹ năng | GIF kỹ năng | Tác dụng | Sát thương | Nhận xét khi chơi |
| --- | --- | --- | --- | --- | --- |
| **Boomato** | Ketchup | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_1_boomato/skill.gif" width="150"> | Khi bị hạ thì phồng to rồi nổ, gây sát thương cho quái quanh đó | 10 (cấp 1) | Phồng to gấp khoảng 2 lần rồi nổ thành vệt đỏ. Đẩy lên trước để chết đúng giữa đám quái là lợi nhất |
| **Broc Hood** | Green Arrow | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_1_broc_hood/skill.gif" width="150"> | Bắn mũi tên lớn, nổ khi trúng | 5 (cấp 2), 6 (cấp 3) | Mũi tên xanh dài, nổ thành vòng sáng xanh trúng nhiều quái |
| **Carrotus** | Carrot Dash | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_1_carrotus/skill.gif" width="150"> | Lao vào quái gần nhất, gây sát thương và đẩy lùi | 20 (cấp 1), 27 (cấp 3) | Lóe vệt cam rồi lướt thẳng từ hàng sau lên sát quái và chém |
| **Axeplant** | Veggie Freeze | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_2_axeplant/skill.gif" width="150"> | Giơ rìu xoay tròn, gây sát thương và làm choáng quái quanh đó | 30 (cấp 1), 40 (cấp 3) | Quái bị choáng có vòng sao quay trên đầu. Rất mạnh khi quái dồn cục |
| **Popcorn** | Pop-Pop | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_2_popcorn/skill.gif" width="150"> | Bắn loạt bỏng ngô rồi nổ lớn trong vùng | 15 (cấp 1), 20 (cấp 3) | Nổ vàng trắng, dọn đám đông tốt. Là MVP ở level 8, 9, 10 |
| **Pumpuddle** | Rotten Pumpkin | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_3_pumpuddle/skill.gif" width="150"> | Ném bí ngô vỡ ra, để lại vũng nhớt làm chậm 4 giây | 8 (cấp 1), 11 (cấp 3) | Vũng màu cam nằm trên đường, quái đi qua bị chậm |
| **Kiwrench** | Chưa đọc tên | – | Vung cờ lê vòng rộng, gây sát thương và đẩy lùi | 35 (cấp 1) | Mới dùng ở cấp 1 nên chưa mở kỹ năng |
| **Chili Mage** | Chưa đọc tên | – | Phép lửa, thiêu đốt mục tiêu và quái gần đó trong 4 giây | 4 (cấp 1) | Mới dùng ở cấp 1. Đòn thường là quả cầu lửa bay |

### 2.4 GIF từng anim của 8 hero đã ra trận

| Hero | Đứng yên | Di chuyển | Đánh | Kỹ năng | Bị hạ |
| --- | --- | --- | --- | --- | --- |
| **Boomato** | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_1_boomato/idle.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_1_boomato/move.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_1_boomato/attack.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_1_boomato/skill.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_1_boomato/die.gif" width="110"> |
| **Broc Hood** | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_1_broc_hood/idle.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_1_broc_hood/move.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_1_broc_hood/attack.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_1_broc_hood/skill.gif" width="110"> | – |
| **Carrotus** | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_1_carrotus/idle.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_1_carrotus/move.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_1_carrotus/attack.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_1_carrotus/skill.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_1_carrotus/die.gif" width="110"> |
| **Axeplant** | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_2_axeplant/idle.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_2_axeplant/move.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_2_axeplant/attack.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_2_axeplant/skill.gif" width="110"> | – |
| **Popcorn** | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_2_popcorn/idle.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_2_popcorn/move.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_2_popcorn/attack.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_2_popcorn/skill.gif" width="110"> | – |
| **Pumpuddle** | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_3_pumpuddle/idle.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_3_pumpuddle/move.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_3_pumpuddle/attack.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_1_3_pumpuddle/skill.gif" width="110"> | – |
| **Kiwrench** | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_3_kiwrench/idle.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_3_kiwrench/move.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_2_3_kiwrench/attack.gif" width="110"> | – | – |
| **Chili Mage** | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_3_chili_mage/idle.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_3_chili_mage/move.gif" width="110"> | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_3_chili_mage/attack.gif" width="110"> | – | <img src="harvest-king-media/hero_theo_do_hiem/hero_3_3_chili_mage/die.gif" width="110"> |

21 hero còn lại chưa có trong tài khoản, nên mới có anim đứng yên ở bảng 2.1. Dấu – là chưa quay được cảnh đủ rõ.

### 2.5 Chỉ số theo cấp thẻ

| Hero | Cấp | Power | ATK | HP | Thẻ lên cấp sau | Seed Token lên cấp sau |
| --- | --- | --- | --- | --- | --- | --- |
| Boomato | 1 | 109 | 10 | 20 | 3 | 25 |
| Boomato | 2 | 147 | 12 | 23 | 6 | 50 |
| Boomato | 3 | 200 | 14 | 27 | 9 | 100 |
| Boomato | 4 | 268 | 16 | 31 | 18 | 250 |
| Boomato | 5 | 356 | 18 | 35 | 24 | 500 |
| Broc Hood | 1 | 95 | 10 | 10 | 3 | 25 |
| Broc Hood | 2 | 123 | 12 | 12 | 6 | 50 |
| Broc Hood | 3 | 166 | 14 | 14 | 9 | 100 |
| Broc Hood | 4 | 223 | 16 | 16 | 18 | 250 |
| Axeplant | 1 | 136 | 20 | 80 | 3 | 25 |
| Axeplant | 2 | 182 | 23 | 92 | 6 | 50 |
| Axeplant | 3 | 243 | 27 | 106 | 9 | 100 |
| Carrotus | 1 | 200 | 20 | 30 | 3 | 25 |
| Carrotus | 2 | 267 | 23 | 35 | 6 | 50 |
| Carrotus | 3 | 359 | 27 | 40 | 9 | 100 |
| Popcorn | 1 | 94 | 15 | 20 | 3 | 25 |
| Popcorn | 2 | 127 | 18 | 23 | 6 | 50 |
| Popcorn | 3 | 169 | 20 | 27 | 9 | 100 |
| Pumpuddle | 1 | 83 | 12 | 20 | 3 | 25 |
| Pumpuddle | 2 | 113 | 14 | 23 | 6 | 50 |
| Pumpuddle | 3 | 150 | 16 | 27 | 9 | 100 |

Quy luật: mỗi cấp ATK và HP tăng khoảng 12–20%, Power tăng khoảng 29–36%. Chi phí 25 → 50 → 100 → 250 → 500 Seed Token và 3 → 6 → 9 → 18 → 24 thẻ, giống nhau ở mọi độ hiếm đã nâng.

### 2.6 Hình dạng theo cấp ghép trong trận

| Huy hiệu | Vũ khí | Ví dụ |
| --- | --- | --- |
| Cấp 1–3 | Gỗ | Boomato cầm que gỗ |
| Cấp 4–6 | Sắt, bạc | Boomato cầm nĩa và ngồi trong đĩa |
| Cấp 7 trở lên | Vàng | Boomato cầm đinh ba vàng |

### 2.7 Tầm đánh và lượng nước

Chỉ hiện trên thẻ trong trận, nên mới đọc được 4 hero.

| Hero | Tầm đánh | Nước cần |
| --- | --- | --- |
| Boomato | Cận chiến | 15 |
| Broc Hood | 6 | 25 |
| Carrotus | Cận chiến | 30 |
| Axeplant | Cận chiến | 40 |

### 2.8 Mastery

Tab Mastery cho thưởng ở cấp 3, 6, 9, 12, 15... Cấp 9 mở perk Legendary. Ví dụ Popcorn: cấp 6 ATK +10%, cấp 12 HP +12%, cấp 15 Special Attack +18%.

## 3. Quân địch (21 loại, 3 thế giới)

Game **không hiện tên và chỉ số** quân địch, nên tên là tên tạm. Sát thương là số đỏ thấy trên màn hình ở level ghi kèm, và tăng dần theo level.

Mỗi quân địch có thư mục riêng `harvest-king-media/enemy_theo_map/enemy_<map>_<thứ tự>_<tên>` (map 1 Nông trại, map 2 Nhà bếp, map 3 Cà chua thối; thứ tự theo lần xuất hiện đầu tiên, cùng đợt thì boss xếp sau), gồm `avatar.png`, `move.gif` (di chuyển), `attack.gif` (đánh), `die.gif` (bị hạ).

### 3.1. Nông trại

| Hình | Tên tạm | Loại | Di chuyển | Đánh | Bị hạ |
| --- | --- | --- | --- | --- | --- |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_1_nong_dan_cam_chia/avatar.png" width="90"> | **Nông dân cầm chĩa**<br>Mũ rơm, yếm xanh, cầm chĩa | Thường | <img src="harvest-king-media/enemy_theo_map/enemy_1_1_nong_dan_cam_chia/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_1_nong_dan_cam_chia/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_1_nong_dan_cam_chia/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_3_nguoi_cam_sung/avatar.png" width="90"> | **Người cầm súng**<br>Mũ lưỡi trai xanh, ôm súng | Thường | <img src="harvest-king-media/enemy_theo_map/enemy_1_3_nguoi_cam_sung/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_3_nguoi_cam_sung/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_3_nguoi_cam_sung/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_4_nguoi_cam_luoi_hai/avatar.png" width="90"> | **Người cầm lưỡi hái**<br>Đầu trọc, kính, yếm xanh, cầm lưỡi hái | Thường, trâu máu | <img src="harvest-king-media/enemy_theo_map/enemy_1_4_nguoi_cam_luoi_hai/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_4_nguoi_cam_luoi_hai/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_4_nguoi_cam_luoi_hai/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_6_nguoi_doi_xo_nem_bom/avatar.png" width="90"> | **Người đội xô ném bom**<br>Xô gỗ trùm đầu, áo hình đầu lâu, cầm bom xanh | Thường | <img src="harvest-king-media/enemy_theo_map/enemy_1_6_nguoi_doi_xo_nem_bom/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_6_nguoi_doi_xo_nem_bom/attack.gif" width="130"> | – |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_2_may_cay/avatar.png" width="90"> | **Máy cày**<br>Máy cày xanh, dàn răng cào rất rộng phía trước | Boss | <img src="harvest-king-media/enemy_theo_map/enemy_1_2_may_cay/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_2_may_cay/attack.gif" width="130"> | – |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_5_xe_tai_cho_thuoc_no/avatar.png" width="90"> | **Xe tải chở thuốc nổ**<br>Xe tải xanh, một người đứng trên thùng cầm thuốc nổ | Boss | <img src="harvest-king-media/enemy_theo_map/enemy_1_5_xe_tai_cho_thuoc_no/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_5_xe_tai_cho_thuoc_no/attack.gif" width="130"> | – |
| <img src="harvest-king-media/enemy_theo_map/enemy_1_7_nong_dan_khong_lo/avatar.png" width="90"> | **Nông dân khổng lồ**<br>Mặt nạ hàn, bụng to, chùy gai, một tay là ống pháo | Boss | <img src="harvest-king-media/enemy_theo_map/enemy_1_7_nong_dan_khong_lo/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_7_nong_dan_khong_lo/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_1_7_nong_dan_khong_lo/die.gif" width="130"> |

| Tên tạm | Gặp lần đầu | Cách đánh và kỹ năng | Sát thương thấy được | Cách đối phó |
| --- | --- | --- | --- | --- |
| **Nông dân cầm chĩa** | Level 1, đợt 1 | Đi bộ tới, đâm chĩa cận chiến. Hay đi thành hàng 3 | 10 (level 4–5, đợt đầu), 20–30 (đợt sau) | Quái cơ bản, đội nào cũng xử lý được |
| **Người cầm súng** | Level 2, đợt 2 | Dừng ở xa, bắn từng viên đạn | 15 (level 5, đợt 2) | Cần hero đánh xa như Broc Hood, hoặc hero cận chiến chạy nhanh áp sát |
| **Người cầm lưỡi hái** | Level 2, đợt 5 | Chém ngang trúng nhiều hero một lần | 15 mỗi mục tiêu (level 4, đợt 2), 55 (level 5, đợt 9) | Đừng dồn cục hero máu thấp trước mặt |
| **Người đội xô ném bom** | Level 4, đợt 4 | Đứng sau ném bom xanh, nổ thành vùng lửa | 15 (level 5, đợt 4), 25–50 (đợt sau), trúng cả vùng | Ưu tiên hạ sớm, vì đứng sau và gây sát thương diện rộng |
| **Máy cày** | Level 1, đợt 4 | Tiến thẳng, quật dàn cào trúng cả hàng hero | 40 mỗi mục tiêu (level 5, đợt 5) | Đứng xa bắn. Tank chỉ để cầm chân |
| **Xe tải chở thuốc nổ** | Level 2, đợt 5 | Mỗi lượt tung 5–6 thỏi thuốc nổ, rơi rải rác rồi nổ. Có nông dân đi kèm | 10 mỗi thỏi (level 4, đợt 5) | Trải hero ra, tránh ăn nhiều thỏi cùng lúc |
| **Nông dân khổng lồ** | Level 5, đợt 10 | Đập chùy gây sát thương vùng, phun lửa từ ống pháo | 45–50 (level 5, đợt 10) | Máu rất dày, cần nhiều hero đánh xa |

### 3.2. Nhà bếp

| Hình | Tên tạm | Loại | Di chuyển | Đánh | Bị hạ |
| --- | --- | --- | --- | --- | --- |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_1_dau_bep_noi_sup/avatar.png" width="90"> | **Đầu bếp nồi súp**<br>Người chui trong nồi, đội nắp vung, cầm muôi | Thường | <img src="harvest-king-media/enemy_theo_map/enemy_2_1_dau_bep_noi_sup/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_1_dau_bep_noi_sup/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_1_dau_bep_noi_sup/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_2_phu_bep_cam_dao/avatar.png" width="90"> | **Phụ bếp cầm dao**<br>Băng đô xanh, tạp dề trắng, dao phay | Thường | <img src="harvest-king-media/enemy_theo_map/enemy_2_2_phu_bep_cam_dao/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_2_phu_bep_cam_dao/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_2_phu_bep_cam_dao/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_4_bep_truong_cam_chao/avatar.png" width="90"> | **Bếp trưởng cầm chảo**<br>Mũ trắng cao, khăn đỏ, chảo gang | Thường, trâu máu | <img src="harvest-king-media/enemy_theo_map/enemy_2_4_bep_truong_cam_chao/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_4_bep_truong_cam_chao/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_4_bep_truong_cam_chao/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_3_nguoi_ban_trung/avatar.png" width="90"> | **Người bán trứng**<br>Nón lá xanh, giỏ trứng | Hỗ trợ, đánh xa | <img src="harvest-king-media/enemy_theo_map/enemy_2_3_nguoi_ban_trung/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_3_nguoi_ban_trung/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_3_nguoi_ban_trung/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_7_dau_bep_cay_can_bot/avatar.png" width="90"> | **Đầu bếp cây cán bột**<br>Mũ rất cao, áo xanh, cây cán bột to | Thường, trâu máu | <img src="harvest-king-media/enemy_theo_map/enemy_2_7_dau_bep_cay_can_bot/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_7_dau_bep_cay_can_bot/attack.gif" width="130"> | – |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_5_ga/avatar.png" width="90"> | **Gà**<br>Gà trắng mào xanh | Lính của boss | <img src="harvest-king-media/enemy_theo_map/enemy_2_5_ga/move.gif" width="110"> | – | – |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_6_xe_tang_trung/avatar.png" width="90"> | **Xe tăng trứng**<br>Xe tăng xanh chở trứng, đầu bếp ngồi trên | Boss | <img src="harvest-king-media/enemy_theo_map/enemy_2_6_xe_tang_trung/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_6_xe_tang_trung/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_6_xe_tang_trung/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_2_8_robot_noi_sup/avatar.png" width="90"> | **Robot nồi súp**<br>Robot hình nồi, tay phải là dao lớn, đầu bếp ngồi trong lái | Boss | <img src="harvest-king-media/enemy_theo_map/enemy_2_8_robot_noi_sup/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_8_robot_noi_sup/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_2_8_robot_noi_sup/die.gif" width="130"> |

| Tên tạm | Gặp lần đầu | Cách đánh và kỹ năng | Sát thương thấy được | Cách đối phó |
| --- | --- | --- | --- | --- |
| **Đầu bếp nồi súp** | Level 7, đợt 1 | Đập muôi cận chiến. **Khi chết, nồi phồng lên rồi nổ** trúng hero đứng gần | 12 (đánh thường), 11 (nổ khi chết), level 7–8 đợt đầu | Hạ từ xa để không ăn vụ nổ |
| **Phụ bếp cầm dao** | Level 7, đợt 3 | Chạy tới chém đòn mạnh, máu thấp | 35 (level 8, đợt 2), 53 (đợt sau) | Hạ trước khi áp sát |
| **Bếp trưởng cầm chảo** | Level 7, đợt 5 | Đập chảo, **làm choáng hero** (vòng sao trên đầu) | 35 (level 8, đợt 2) | Nhiều hero cùng đánh, vì từng con bị choáng liên tục |
| **Người bán trứng** | Level 7, đợt 4 | Ném trứng từ xa. **Ném trứng cho đồng đội để hồi máu** (số màu xanh) | Hồi +70 cho đồng đội (level 8, đợt 4) | Mục tiêu ưu tiên số 1 của thế giới 2 |
| **Đầu bếp cây cán bột** | Level 7, đợt 6 | Quật ngang trúng nhiều hero một lần | 18 mỗi mục tiêu (level 8, đợt 4), 49–60 (level 7, đợt 8) | Giống lưỡi hái nhưng mạnh hơn |
| **Gà** | Level 7, đợt 5 | Đi cùng xe tăng trứng, chạy nhanh, mổ cận chiến | 10 (level 8, đợt 5) | Hero đánh vùng dọn rất nhanh |
| **Xe tăng trứng** | Level 7, đợt 5 | Bắn trứng nổ vùng, có gà chạy theo hai bên | 11–12 mỗi mục tiêu (level 7–8, đợt 5) | Dọn gà trước rồi dồn vào xe |
| **Robot nồi súp** | Level 7, đợt 10 | Xoay dao chém cả vòng quanh người. Nổ lớn khi chết | 54 mỗi mục tiêu (level 7, đợt 10) | Broc Hood và Popcorn đứng ngoài tầm dao |

### 3.3. Cà chua thối

| Hình | Tên tạm | Loại | Di chuyển | Đánh | Bị hạ |
| --- | --- | --- | --- | --- | --- |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_1_ca_chua_thoi/avatar.png" width="90"> | **Cà chua thối**<br>Củ xanh rêu, răng nanh, cầm hai khúc xương | Thường | <img src="harvest-king-media/enemy_theo_map/enemy_3_1_ca_chua_thoi/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_3_1_ca_chua_thoi/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_3_1_ca_chua_thoi/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_2_bong_cai_thoi/avatar.png" width="90"> | **Bông cải thối**<br>Bông cải xanh rêu cắm xương, cầm cung | Thường, đánh xa | <img src="harvest-king-media/enemy_theo_map/enemy_3_2_bong_cai_thoi/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_3_2_bong_cai_thoi/attack.gif" width="130"> | – |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_4_ca_rot_thoi/avatar.png" width="90"> | **Cà rốt thối**<br>Cà rốt khâu vá, bịt mắt xanh, dao đá | Thường | <img src="harvest-king-media/enemy_theo_map/enemy_3_4_ca_rot_thoi/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_3_4_ca_rot_thoi/attack.gif" width="130"> | – |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_3_cu_thoi_cam_gay/avatar.png" width="90"> | **Củ thối cầm gậy**<br>Củ xanh rêu, mày xanh, gậy có hình bàn tay | Thường, trâu máu | <img src="harvest-king-media/enemy_theo_map/enemy_3_3_cu_thoi_cam_gay/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_3_3_cu_thoi_cam_gay/attack.gif" width="130"> | – |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_5_dua_hau_thoi/avatar.png" width="90"> | **Dưa hấu thối**<br>Dưa hấu xác sống có ria xanh, búa phát sáng, khói hồng | Boss | <img src="harvest-king-media/enemy_theo_map/enemy_3_5_dua_hau_thoi/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_3_5_dua_hau_thoi/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_3_5_dua_hau_thoi/die.gif" width="130"> |
| <img src="harvest-king-media/enemy_theo_map/enemy_3_6_ca_tim_khong_lo/avatar.png" width="90"> | **Cà tím khổng lồ**<br>Cà tím to, mày xanh cau có, chùy gai | Boss | <img src="harvest-king-media/enemy_theo_map/enemy_3_6_ca_tim_khong_lo/move.gif" width="110"> | <img src="harvest-king-media/enemy_theo_map/enemy_3_6_ca_tim_khong_lo/attack.gif" width="130"> | <img src="harvest-king-media/enemy_theo_map/enemy_3_6_ca_tim_khong_lo/die.gif" width="130"> |

| Tên tạm | Gặp lần đầu | Cách đánh và kỹ năng | Sát thương thấy được | Cách đối phó |
| --- | --- | --- | --- | --- |
| **Cà chua thối** | Level 10, đợt 1 | Đập xương. **Khi chết phồng to rồi nổ**, giống hệt Boomato của mình | 10 (đợt 1–2), 20 (đợt 4); nổ khi chết 10 cả vùng | Hạ từ xa để không ăn vụ nổ |
| **Bông cải thối** | Level 10, đợt 3 | Bắn cung từ xa, giống Broc Hood | Chưa tách được số | Cần tầm bắn xa hơn hoặc hero lao vào |
| **Cà rốt thối** | Level 10, đợt 4 | Lao tới chém đòn rất đau, giống Carrotus | 75 (level 10, đợt 9) | Làm chậm bằng vũng của Pumpuddle |
| **Củ thối cầm gậy** | Level 10, đợt 3 | Đi đầu chịu đòn, quật gậy cận chiến | 15 (level 10, đợt 3) | Tank mở đường, cần nhiều sát thương đơn |
| **Dưa hấu thối** | Level 10, đợt 5 | Nhảy tới, giáng búa nứt đất, trúng cả vùng. Là bản xác sống của Wathormelon | 30–63 (level 10, đợt 5) | Dồn hero cấp cao, để tank ăn cú búa |
| **Cà tím khổng lồ** | Level 10, đợt 10 | Nhảy từng bước, đập chùy trúng cả vùng | 63–100 (level 10, đợt 10) | Khống chế và làm chậm, đánh từ xa |

**Ba điều đáng chú ý:**

- Quái thế giới 3 là **bản xác sống của chính hero mình** (cà chua, bông cải, cà rốt, dưa hấu có ria), giữ luôn kỹ năng gốc.
- Mỗi thế giới có đủ vai: con cơ bản, con đánh xa, con trâu máu, con gây rối (ném bom, hồi máu).
- Mỗi thế giới có boss riêng, xuất hiện ở đợt 5 và đợt 10.

## 4. Perk và vòi tưới

### 4.1 Perk trong trận (từ level 4)

Mỗi lần đầy thanh XP được chọn 1 trong 3.

| Nhóm | Perk | Common | Rare | Epic |
| --- | --- | --- | --- | --- |
| Hero | Tốc độ đánh | +10% | +20% | +30% |
| Hero | Sát thương | +10% | +25% | +50% |
| Hero | Máu tối đa | +10% | +25% | +50% |
| Hero | Tầm đánh (Broc, Popcorn, Chili) | +15% | – | – |
| Hero | Vùng ảnh hưởng (Popcorn, Axeplant, Kiwrench) | +15% | +25% | +50% |
| Hero | Kỹ năng riêng mạnh hơn | +15% | +40% | +80% |
| Đội | Cây cấp thấp nhất tăng cấp | +2 cấp | +4 cấp | – |
| Đội | Cây cấp cao nhất tăng cấp | +2 cấp | – | – |
| Đội | 3 cây ngẫu nhiên | +1 cấp | – | – |
| Đội | 3 ô khóa giảm giá mở | Có | – | – |
| Vòi tưới | Sát thương vòi | +25% | +75% | – |
| Kinh tế | Xu nhận ngay | +4 | +8 | +16 |
| Kinh tế | Xu sau mỗi đợt | +2 | – | +6 |
| Kinh tế | XP sau mỗi đợt | +25 | +50 | – |
| Kinh tế | XP mỗi ô khóa mở được | +25 | – | – |
| Kinh tế | Reroll miễn phí | – | 1 lần | – |
| Căn cứ | Hồi máu căn cứ | 30% | 60% | – |

### 4.2 Vòi tưới ở cấp 1

| Vòi tưới | Độ hiếm | Sát thương | Tốc độ quay | Lượng nước | Kỹ năng |
| --- | --- | --- | --- | --- | --- |
| Thanh gỗ (vòi ban đầu) | Common | 10 | 45 | 10 | Cân bằng tốc độ và lượng nước |
| Bladed (cưa vàng) | Common | 30 | 90 | 5 | Tưới ít nhưng gây sát thương lớn khi chạm quái |
| Fast (ống thép) | Uncommon | 8 | 60 | 8 | Quay nhanh, chạm quái nhiều hơn, mỗi lượt tưới ít hơn |
| Xương rồng | Uncommon | 15 | 40 | 8 | Tia gai văng ra khi trúng, 10 sát thương cho quái gần đó |
| Dây leo | Rare | 18 | 40 | 12 | Gây độc khi chạm quái |
| Đồng hồ xanh | Rare | 18 | 30 | 16 | Hồi 3 máu cho căn cứ với mỗi cây chạm vào |
| Găng đấm | Epic | 12 | 45 | 12 | Đấm 40 sát thương và đẩy lùi khi quay về phía quái |
| Ống tre | Epic | 15 | 50 | 16 | Mỗi vòng bắn 1 đạn tre tự tìm quái gần nhất, 50 sát thương và gây độc |
| Băng | Epic | 36 | 25 | 20 | Quay chậm, đánh mạnh, làm chậm quái 4 giây |
| Đũa sao | Legendary | 10 | 72 | 7 | Tăng 2 máu tối đa cho đồng đội |
| Tia sét | Legendary | 18 | 45 | 12 | Sét đánh quái ở xa nhất, 64 sát thương |
| Ống lửa đỏ | Legendary | 12 | 60 | 6 | Quay nhanh, tưới ít, đốt mọi quái chạm vào trong 2 giây |
| Rồng lửa | Mythical | 30 | 50 | 12 | Mỗi vòng phun lửa 1 lần, đốt mọi quái phía trước trong 3 giây |

Game chỉ cho biết tên Fast và Bladed, các tên khác đặt theo hình.

### 4.3 Vòi tưới theo cấp

| Vòi tưới | Cấp | Sát thương | Tốc độ quay | Lượng nước |
| --- | --- | --- | --- | --- |
| Thanh gỗ (vòi ban đầu) | 1 | 10 | 45 | 10 |
| Thanh gỗ (vòi ban đầu) | 2 | 12 | 45 | 11 |
| Thanh gỗ (vòi ban đầu) | 3 | 14 | 45 | 11 |
| Thanh gỗ (vòi ban đầu) | 4 | 16 | 45 | 11 |
| Fast (ống thép) | 1 | 8 | 60 | 8 |
| Fast (ống thép) | 3 | 11 | 60 | 9 |
| Bladed (cưa vàng) | 1 | 30 | 90 | 5 |
| Bladed (cưa vàng) | 3 | 40 | 90 | 6 |
| Bladed (cưa vàng) | 4 | 46 | 90 | 6 |

## 5. Chức năng và mốc mở khóa

| Chức năng | Mốc mở | Ghi chú |
| --- | --- | --- |
| Năng lượng | Có sẵn | Tối đa 30, mỗi trận tốn 3, thắng được trả lại 3 |
| Deck hero | Có sẵn | 5 ô hero. Tổng cấp hero tăng ATK cả đội: 0,05% ở tổng 10–18, 0,1% ở 21–22 |
| Sprinklers (vòi tưới) | Có sẵn | 3 ô trang bị, trong trận đặt tối đa 4 vòi, đặt rồi không ghép hay thay được |
| Shop | Sau level 2 | 4 tab: Bundles, Offers, Packs, Others |
| Veggie Pass | Sau level 2 | Mùa 30 ngày, 3 hàng: Free, Premium, Ultimate |
| Điểm danh 7 ngày (Rewards) | Sau level 2 | Có thể xem quảng cáo để nhận gấp đôi |
| Thanh XP và perk | Level 4 | Đầy thanh thì chọn 1 trong 3 perk. Đổi perk 10 gem, lấy cả 3 thì xem quảng cáo |
| Tasks (nhiệm vụ) | Sau level 4 | Ngày và tuần, 5 mốc điểm |
| Búa | Level 5 | Phá 1 ô khóa. Lần đầu miễn phí, sau xem quảng cáo |
| Daily Gifts | Level 5 | 1 quà miễn phí mỗi 4 giờ, 4 quà xem quảng cáo |
| Artifact | Sau level 5 | Đào bằng chìa khóa. 10 lần đào chắc chắn có Epic, 70 lần có Legendary. 3 lượt quảng cáo mỗi ngày |
| Tốc độ x2 | Level 3 | Miễn phí 3 phút lần đầu. Sau đó 1 quảng cáo mỗi ngày được 15 phút, hoặc mua gói |
| Quảng cáo ép xem | Từ sau level 7 | Xuất hiện khi rời màn nhận thưởng |
| Farm Journey (Chain Offer) | Sau level 8 | 2 ô đầu miễn phí (mỗi ô 10 thẻ Common), ô 3 giá 26.000đ, rồi lại tới ô miễn phí |
| Xẻng | Level 9 | Nhổ cây trồng sang ô khác. Lần đầu miễn phí, sau xem quảng cáo |
| Gold Blocker (ô vàng) | Level 10 | Không mở bằng xu. Phải ghép cây sao cho Buff Pattern quét trúng đủ số lần. Mở xong được thưởng xu |
| VIP, Exclusive Hero | Sau level 9–10 | Gói Dragun Fury 208.000đ: 15 thẻ hero, 4.000 Seed Token, 250 gem, còn 24 giờ |
| Farm | Level 14 | Chưa tới |
| Modes | Level 15 | Chưa tới |
| Runes | Khóa | Chưa rõ level |

## 6. Nhiệm vụ và quà

### 6.1 Tasks

Mỗi nhiệm vụ cho 20 điểm.

| Loại | Nhiệm vụ | Điểm |
| --- | --- | --- |
| Ngày | Nâng cấp 1 hero | 20 |
| Ngày | Qua 2 level | 20 |
| Ngày | Qua 2 đợt boss | 20 |
| Ngày | Hạ 30 quái | 20 |
| Ngày | Qua 5 đợt | 20 |
| Ngày | Thu 500 Seed Token | 20 |
| Ngày | Mở 1 pack | 20 |
| Ngày | Chơi 15 phút | 20 |
| Tuần | Nâng cấp 5 hero | 20 |
| Tuần | Qua 5 level | 20 |
| Tuần | Qua 5 đợt boss | 20 |
| Tuần | Hạ 200 quái | 20 |
| Tuần | Qua 20 đợt | 20 |
| Tuần | Thu 3.000 Seed Token | 20 |
| Tuần | Mở 5 pack | 20 |
| Tuần | Chơi 90 phút | 20 |

| Mốc điểm | Quà ngày | Quà tuần |
| --- | --- | --- |
| 30 | 10 gem | 25 gem |
| 60 | 1 Common pack | 1 Uncommon pack |
| 90 | 1 Uncommon pack | 1 Rare pack |
| 120 | 1 Rare pack | 1 Epic pack |
| 160 | 1 chìa khóa | 2 chìa khóa |

### 6.2 Daily Gifts

| Quà | Cách nhận |
| --- | --- |
| 120 Seed Token | Miễn phí, 4 giờ một lần |
| 60 Tool | Xem quảng cáo |
| 30 gem | Xem quảng cáo |
| 6 thẻ Uncommon | Xem quảng cáo |
| 1 Common pack | Xem quảng cáo |

### 6.3 Điểm danh 7 ngày

| Ngày | Quà |
| --- | --- |
| 1 | 50 gem |
| 2 | 1 Uncommon pack |
| 3 | 1 Rare pack |
| 4 | 2 chìa khóa |
| 5 | 1.500 Seed Token |
| 6 | 1 Rare pack |
| 7 | 1 Epic pack |

### 6.4 Veggie Pass (6 mốc đầu)

| Mốc | Free | Premium | Ultimate |
| --- | --- | --- | --- |
| 1 | 5 thẻ Common | 10 thẻ Rare | 15 thẻ Rare, 1 chìa khóa |
| 2 | 250 Seed Token | 1.000 Seed Token, 100 gem | 1.500 Seed Token, 150 gem |
| 3 | 5 thẻ Common | Nhận ngay Pitshot | 6 thẻ Ad-Free, 2 chìa khóa |
| 4 | 1 thẻ Ad-Free | 3 thẻ Ad-Free, 10 thẻ Rare | Nhận ngay Stariken |
| 5 | 500 Seed Token | 2.000 Seed Token | 3.000 Seed Token, 50 gem |
| 6 | 10 thẻ Rare | 3 chìa khóa, 100 gem | 5 chìa khóa, 150 gem |

## 7. Shop

### 7.1 Giá

| Gói | Loại | Giá | Nội dung | Ghi chú |
| --- | --- | --- | --- | --- |
| Starter Deal | Gói | 78.000đ | 10 thẻ Lemurai, 100 gem, 1 Epic pack | Mua 1 lần, còn 13 ngày 23 giờ, ghi giảm từ 780.000đ |
| Starter No Ads | Gói | 157.000đ | Bỏ quảng cáo ép xem, 250 gem, 1 Legendary pack, 2 thẻ Ad-Free | Quảng cáo nhận thưởng vẫn còn |
| Premium No Ads | Gói | 316.000đ | Bỏ quảng cáo ép xem, 1.000 gem, 1 Mythical pack, 5 thẻ Ad-Free | Quảng cáo nhận thưởng vẫn còn |
| Some Gems | Gem | Xem quảng cáo | 20 gem | – |
| Pile of Gems | Gem | 26.000đ | 100 gem | Lần đầu tặng thêm 10 |
| Pot of Gems | Gem | 131.000đ | 550 gem | Lần đầu tặng thêm 50 |
| Crate of Gems | Gem | 263.000đ | 1.200 gem | Lần đầu tặng thêm 120 |
| Barrel of Gems | Gem | 1.300.000đ | 6.500 gem | Lần đầu tặng thêm 650 |
| Wagon of Gems | Gem | 2.650.000đ | 14.000 gem | Lần đầu tặng thêm 1.400 |
| Some Seeds | Seed Token | Miễn phí 1 lần, sau đó xem quảng cáo | 200 Seed Token | – |
| Pile of Seeds | Seed Token | 100 gem | 1.000 Seed Token | – |
| Heap of Seeds | Seed Token | 450 gem | 5.000 Seed Token | – |
| Bag / Basket / Crate of Seeds | Seed Token | Chưa đọc rõ | 10.000 / 20.000 / 50.000 Seed Token | – |
| Epic Pack | Seed pack | 250 gem, hoặc 1 quảng cáo/ngày | Xem bảng tỷ lệ | – |
| Legendary Pack | Seed pack | 500 gem | Xem bảng tỷ lệ | – |
| Mythical Pack | Seed pack | 1.000 gem | Xem bảng tỷ lệ | Tối đa 5 lần/ngày, chắc chắn có hero Legendary |
| Speed Up 24 giờ | Tốc độ x2 | 26.000đ | Trận đấu nhanh x2 | Lần đầu tặng 100 gem |
| Speed Up 72 giờ | Tốc độ x2 | 52.000đ | Trận đấu nhanh x2 | Lần đầu tặng 250 gem |
| Speed Up vĩnh viễn | Tốc độ x2 | 394.000đ | Trận đấu nhanh x2 | Lần đầu tặng 500 gem |
| Daily Offers | Ưu đãi ngày | Seed Token | Ví dụ: 15 thẻ Boomato giá 300 Seed Token; 1 ô quà miễn phí 200 Seed Token | Làm mới giá 20 gem; ô thêm mở ở level 5, 10, 20, 30 |
| Skip-It | Bỏ qua quảng cáo | Chưa đọc | Nhận thưởng mà không cần xem quảng cáo | – |
| Dragun Fury (Exclusive Hero) | Gói hero | 208.000đ | 15 thẻ hero, 4.000 Seed Token, 250 gem | Mua 1 lần, đếm ngược 24 giờ |
| Farm Journey | Chain Offer | 26.000đ ở ô 3 | Ô 1, 2 miễn phí: mỗi ô 10 thẻ Common; ô 3 trả phí: 50 thẻ Common | Mở lần lượt, còn 1 ngày 23 giờ |

### 7.2 Tỷ lệ mở seed pack

Epic và Legendary còn thiếu Seed Token, Tool và hero Common, Uncommon, Rare.

| Pack | Nhận được | Số lượng | Tỷ lệ |
| --- | --- | --- | --- |
| Mythical | Hero Epic | 6–12 | 100% |
| Mythical | Hero Legendary | 4–8 | 100% |
| Mythical | Hero Mythical | 2–4 | 50% |
| Mythical | Hero Rare | 15–25 | 100% |
| Mythical | Hero Uncommon | 18–34 | 100% |
| Mythical | Hero Common | 18–38 | 100% |
| Mythical | Seed Token | 900–1200 | 100% |
| Mythical | Tool | 120–200 | 100% |
| Mythical | Vòi tưới Common | 5–10 | 100% |
| Mythical | Vòi tưới Uncommon | 4–8 | 100% |
| Mythical | Vòi tưới Rare | 4–8 | 100% |
| Mythical | Vòi tưới Epic | 1–2 | 100% |
| Legendary | Hero Epic | 2–4 | 100% |
| Legendary | Hero Legendary | 2–4 | 50% |
| Legendary | Vòi tưới Common | 2–4 | 100% |
| Legendary | Vòi tưới Uncommon | 2–4 | 100% |
| Legendary | Vòi tưới Rare | 2–4 | 100% |
| Legendary | Vòi tưới Epic | 1–2 | 50% |
| Legendary | Vòi tưới Legendary | 1 | 50% |
| Epic | Hero Epic | 1 | 50% |
| Epic | Hero Legendary | 1 | 10% |
| Epic | Vòi tưới Common | 1–2 | 100% |
| Epic | Vòi tưới Uncommon | 1–2 | 100% |
| Epic | Vòi tưới Rare | 1–2 | 100% |
| Epic | Vòi tưới Epic | 1 | 25% |
| Epic | Vòi tưới Legendary | 1 | 10% |

## 8. Luật chơi

- **Tiền tệ:** xu (chỉ trong trận), Seed Token (nâng hero), Tool (nâng vòi), gem (cao cấp), năng lượng (vào trận), chìa khóa (đào Artifact).
- Vòi tưới quay ở giữa ruộng 24 ô. Cây đủ nước thì sinh hero đi đánh. Vòng ngoài gần như không được tưới, chỉ hợp để chờ ghép.
- Ghép được khi **cùng loại và cùng cấp huy hiệu**. Mỗi lần ghép, các ô trong Buff Pattern được +1 cấp, ô khóa trong vùng đó giảm 2 xu.
- **Ô vàng** chỉ mở bằng Buff Pattern, không mở được bằng xu.
- Reroll mỗi đợt: 6 xu, rồi 12 xu. Không đủ xu thì nút đổi sang giá 20 gem.
- Mỗi đợt nhận khoảng 8 xu. Đợt 5, 10 (và 15) là boss.
- Đặt tối đa 4 vòi, đặt rồi không ghép và không thay được.

**Cách chơi hiệu quả đã kiểm chứng qua 10 level:** lấp 8 ô vòng trong trước; dùng 6 xu reroll đầu tiên mỗi đợt; ghép cây có Buff Pattern quét trúng nhiều cây khác; ưu tiên perk kinh tế ở đầu trận và perk sát thương vùng (Popcorn) ở giữa trận.

## 9. Bài học cho fish-king

**Về art (hợp với thế mạnh 2D của bạn)**

- **Tái dùng hero làm quái.** Quái thế giới 3 là hero đổi màu xanh rêu, thêm vết khâu và xương. fish-king có thể làm bản "cá ma" từ hero11 và hero21, dùng lại rig Spine và anim có sẵn.
- **Đổi vũ khí theo cấp ghép:** gỗ, bạc, vàng. Chỉ cần đổi attachment trong Spine, không phải vẽ nhân vật mới.
- **Mỗi nhân vật ít anim.** Nhìn trong trận chỉ có đi (nảy, nghiêng người), đánh, bị hạ (chớp trắng, tan khói) và 1 kỹ năng. Cái chết của hero là vệt màu theo loại quả.
- **Quái một tông xanh dương, hero nhiều màu.** Trận đông vẫn phân biệt được phe.

**Về thiết kế trận**

- **Mỗi thế giới 4–5 quái thường và 2–3 boss** là đủ cho 3–6 level.
- **Boss cũ dùng lại** ở level 6, rồi hai boss cùng lúc ở level 8. Tăng độ khó mà không tốn art.
- **Quái hồi máu và quái nổ khi chết** buộc người chơi đổi cách đánh, thay vì chỉ tăng máu.
- **Cứ 1–2 level lại mở một thứ mới:** perk (4), búa (5), thế giới mới (7), xẻng (9), ô vàng (10).
- **Bàn mở rộng dần:** 8, 16 rồi 24 ô qua 3 level đầu.

**Về kiếm tiền**

- **Quảng cáo tự chọn đặt ở lúc người chơi thấy thiếu:** ô shop thứ ba, thưởng pack gấp đôi, lấy cả 3 perk, x2 tốc độ.
- **Quảng cáo ép xem chỉ bật sau level 7,** khi người chơi đã quen game.
- **Chain Offer cho nhận miễn phí 2 ô đầu** rồi mới tới ô trả tiền, khác bản đã phân tích trước (trả tiền ngay ô đầu).

**Nên tránh**

- Nút reroll tự đổi từ xu sang gem ở cùng vị trí, dễ bấm nhầm.
- Từ level 8, mỗi lần thắng đều gặp quảng cáo và popup bán hàng liên tiếp, cắt mạch chơi.

## 10. Phần còn thiếu

- GIF đánh và kỹ năng của 21 hero chưa sở hữu (phải mở được hero trong pack mới quay được).
- GIF kỹ năng của Kiwrench, Chili Mage (cần thẻ cấp 3 mới mở kỹ năng); GIF bị hạ của Broc Hood, Axeplant, Popcorn, Pumpuddle, Kiwrench.
- GIF bị hạ của người ném bom, máy cày, xe tải, đầu bếp cán bột, gà, bông cải thối, cà rốt thối, củ thối.
- Video level 9 không chuyển được sang chỗ mình xử lý, nên không có GIF từ level này và chưa ghi rõ boss đợt 10, 15.
- Farm (level 14), Modes (level 15), Runes, giá Veggie Pass, giá các gói Seed Token lớn, phần đầu bảng tỷ lệ Epic và Legendary.
