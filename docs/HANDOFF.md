# HANDOFF — README profile GTA VI (đọc file này trước khi sửa)

Repo: `luchub-19/luchub-19` (công khai). Thư mục máy: `~/linktink/luchub-19`. Cập nhật lần cuối: 2026-11-29 (T4.3: rút gọn mục 6–8, ghi chú v3 chuyển sang docs/archive/).
File này là nguồn sự thật cho các session sau. Đọc xong là biết: mục tiêu, đã quyết gì, đã làm gì, sai ở đâu, làm gì tiếp.

## 1. Mục tiêu và ràng buộc của chủ repo
- Profile GitHub "đẹp, thú vị, ấn tượng, sinh động" theo chất **GTA VI** (không phải GTA IV — chủ repo đã sửa).
  GTA VI đã phát hành **19/11/2026** (PS5, Xbox Series X|S; chưa thấy nguồn về PC).
- Chủ repo là người Việt, yêu cầu **trả lời bằng tiếng Việt**; README viết **tiếng Anh**.
- Muốn được **hỏi nhiều câu ở nhiều giai đoạn** để xác nhận ngữ cảnh, và muốn tham khảo nhiều nguồn uy tín.
- **Luật cứng:** không thêm Claude làm co-author (không `Co-Authored-By`, không "Generated with Claude Code").
  Commit dùng email noreply: `237688683+luchub-19@users.noreply.github.com` (cấu hình riêng cho repo này, không dùng email git global).
- **Không link hay nhắc tên repo riêng tư** trên README công khai (xem danh sách repo riêng tư trong memory cục bộ của Claude, không ghi ở đây).
  Kiểm tra bằng `gh repo view <repo> --json isPrivate` trước khi link bất kỳ repo nào.
- Liên hệ công khai: chỉ GitHub (không email, không mạng xã hội).

## 2. Quyết định đã xác nhận với chủ repo
| Mục | Chọn |
|---|---|
| Mục đích | Khoe cá tính, làm cho vui |
| Ngôn ngữ README | Tiếng Anh |
| Phong cách | Hoàng hôn trailer (hồng, cam, tím, cyan) |
| Nội dung | Giới thiệu, tech stack, dự án nổi bật, thống kê GitHub |
| Khung ý tưởng | Poster + logo, điện thoại trong game, chỉ số nhân vật (HUD), chọn nhiệm vụ |
| Hoạt ảnh | Vừa phải |
| Widget | Tự sinh bằng GitHub Actions (không phụ thuộc dịch vụ ngoài) |
| Món phụ | Radio, rắn ăn contribution, bộ đếm lượt xem (**bộ đếm chưa làm**: cần dịch vụ ngoài) |
| Tên trên logo | `luchub-19` |
| Giọng văn | Ngầu, ngắn gọn |
| Tech stack | C/C++, Python, TypeScript, Linux |
| Sao truy nã | Theo số commit 30 ngày (1/10/30/60/100/200 commit → 1..6 sao) |
| Radio | Tĩnh, tự chọn bài. Đã có: LUCHUB FM 19.11, HUMBLE. / Wow. / Goodbyes |

### Quyết định đợt 5 (sau phản hồi v1)
- Bố cục các mục dưới banner/HUD: **áp phích nhân vật kiểu Rockstar `Only in Leonida`** (ảnh nền + hình cắt tiền cảnh + hook + tiểu sử ngôi thứ ba + câu thoại), dùng cho chủ repo và từng dự án.
- Nội dung giới thiệu: **chỉ dùng dữ liệu repo công khai** (không bịa thông tin cá nhân). Chủ repo đã duyệt nguyên văn các câu hiện có (xem mục 6).
- Ảnh thật: **Claude tự chụp vibeKing đang chạy**. Đã build trong thư mục tạm của session (raylib 5.5 + CMake, không cài vào hệ thống);
  cần `xvfb` + `xdotool` (apt, chủ repo chạy sudo) để chạy ở màn hình ảo, tránh đụng desktop thật. Sprite `atlas.png` của game là Kenney CC0 (khử màu), dùng làm hình cắt được.
- Thẻ CLASSIFIED: **giữ nhưng làm đẹp hơn** (hồ sơ mật có chủ đích, không lộ tên dự án riêng tư).

### Quyết định đợt v3 (2026-11-27, chỉ lập plan, chưa làm) — xem `docs/PLAN-v3.md`
Phản hồi: trang vẫn "bị AI, bóng bẩy bên ngoài nhưng rỗng và sơ sài"; xe và đèn ở banner ngược hướng.
Chốt: làm lại **toàn trang** theo kiểu **tranh minh họa Rockstar** (code thủ tục + hậu kỳ raster, không sinh ảnh AI), định dạng lai raster + SVG/SMIL,
banner **Ocean Drive lúc chạng vạng**, **không có người làm nhân vật chính** (kể chuyện bằng đồ vật; được có bóng người nhỏ ở xa), xe thể thao 80s,
logo xếp tầng có cảnh trong ruột chữ, thêm mission `didau`, hồ sơ = bàn làm việc cạnh cửa sổ, loadout = vòng chọn vũ khí + đồ vật minh họa, cả trang 3–5 MB.
**SMIL chạy tốt trên GitHub thật** (chủ repo xác nhận). Chủ repo không có ảnh game → dùng nguồn công khai.

### Quyết định sau T0.1 (2026-11-27)
- HUD v3: dưới 6 sao có **hàng icon bằng chứng** (kiểu CCTV/mặt/quần áo/xe/vũ khí), map sang số liệu GitHub công khai.
- Tiền trên HUD: **2 số, ngân hàng (tím) = contribution năm × 10, tiền mặt (xanh lá) = commit 30 ngày × 10** (thay cho cash + earned).
- Mặt tiền Art Deco: **giữ pastel**, thêm viền trắng và vài điểm vàng kim.

### Quyết định cho T1.1 (2026-11-27)
- Biển neon trên mặt tiền: **tên khách sạn tự đặt** (CORAL, SEAGLASS, LUNA, PALMETTO, SOLANA; tránh tên khách sạn thật ở Ocean Drive) + **một dấu riêng** `LUCHUB` (chữ dọc trên tháp) và `HOTEL` trên mái che.
- Chóp tháp giữa: **kiểu ống khói tàu neon** (REFERENCES D6), mũ bậc + cột cờ ngắn; không dùng chóp kim (D13 chưa có nguồn).
- Thêm ngoài danh sách bắt buộc: **góc bo Streamline (D7), phù điêu nhiệt đới (D9), sảnh terrazzo (D11)**.

### Quyết định cho T1.2 (2026-11-27)
- Xe chữ ký: **trắng, targa, sọc mảnh 2 màu (hồng + cam)**, trạng thái chính **đèn lật mở + bật, đang chạy**.

### Quyết định cho T1.4 (2026-11-27; PLAN mục G không có câu cho T1.4, chủ repo chốt trước khi vẽ)
- Kiểu biển: **chữ khối Tilt Neon + chữ viết tay một nét (Neonderthaw) + hình ống (icon) + viền khung/đèn chạy**.
- Nhấp nháy: **chữ hỏng chập chờn + khởi động lần lượt + bật/tắt cả biển (đối pha NO/VACANCY) + rung nhẹ độ sáng**.
- Chữ mẫu: tên khách sạn đã chốt + biển phụ chung chung (VACANCY, BAR, OPEN). Phần cứng: **đủ ở gần, giản lược ở xa**.

### Quyết định cho T1.5 (2026-11-28; PLAN mục G không có câu cho T1.5, chủ repo chốt trước khi vẽ)
- Mặt trời dẹt: **lộ qua khe giữa hai khách sạn** (phố cắt thẳng trục mặt trời, tháp xa che nửa dưới); thêm khung phụ chỉ có trời + nước nhìn về phía tây (vịnh Biscayne) để xem hình dẹt, **không dùng cho banner**.
- Mây: **tháp mây tích có khối + nét mực** (đáy phẳng, nắng thấp chiếu từ dưới lên), phía đông thêm mây vệt tầng thấp.
- Chòi cứu hộ: **3 mẫu, mỗi mẫu một dáng** (hộp mái nghiêng, mái chữ A có tia nắng, tháp lục giác), pastel + số hiệu nhỏ (số hiệu là tự đặt, REFERENCES D17).
- Kể chuyện bằng bóng nhỏ: **cặp đôi đi dạo + người trượt patin**, **người câu cá cuối cầu tàu**, **bồ nông lướt thấp trên sóng** (một con đậu cột đèn), **mòng biển nhỏ ở xa**. Đồ vật kể chuyện trên cát: dấu chân từ vỉa hè xuống nước + dép bỏ lại.

### Quyết định cho T1.6 (2026-11-28; trả lời câu PLAN mục G cho T1.6/T3.2, chủ repo chốt trước khi vẽ)
- Terminal trên laptop: **`npm run dev` của didau (frontend) + `git log --oneline` của didau**. Chỉ lệnh thật của repo công khai (didau đã kiểm `isPrivate=false`;
  tên/version `didau-frontend@0.1.0`, cổng 5173 lấy từ `frontend/package.json` + README; 5 commit lấy bằng `gh api`, nhánh `main`). Số version Vite chưa chạy thật (xem `laptop.py`).
- Sticker nắp laptop: **câu "Works on my machine." (đã duyệt) + chim cánh cụt tự vẽ (kính hồng, khăn cyan, không chép Tux) + sao truy nã 1–6 sao + mép bong + vết dán đè**.
- Đồ uống: **cà phê đen trong cốc sứ**. Chi tiết thật cá nhân: **không** (chỉ chi tiết trung tính; giấy note dùng câu đã duyệt "One more commit.").

### Quyết định cho T2.1 (2026-11-28) — bố cục banner
- Chủ repo chọn **B · một điểm tụ, nhìn dọc Ocean Drive về bắc** (điểm tụ 58%, khách sạn lùi dần bên trái, cọ + biển bên phải, logo trên trục điểm tụ, tagline dải dưới giữa).
  Bỏ A (sân khấu ngang) và C (góc thấp, xe lớn). Phác thảo: `docs/style/t21-layout.jpg` (+ `-a/-b/-c.jpg`), script `tools/art/sample_t21.py`.
- Việc phải làm thêm trước/khi dựng T2.3: (1) `car.py` thêm góc nhìn sau/3/4 (bản phác chỉ ép ngang hình nhìn ngang để giả);
  (2) `deco.py` thêm chế độ phối cảnh cho dãy lùi (bản phác dùng "tấm phông" chính diện, cửa sổ không hội tụ);
  (3) hoạt ảnh xe đi về điểm tụ = co + dịch (không phải "chạy sang phải" như STYLE 6 ghi) — đã làm ở T2.4 theo cách này, chờ chủ repo xác nhận.

### Quyết định cho T3.1 (2026-11-28; PLAN mục G không có câu cho T3.1, chủ repo chốt trước khi vẽ) — dải tiêu đề chương
- Vật: 01 biển tên đường · 02 bảng neon · 03 biển quảng cáo · 04 tấm vé · **05 đổi khỏi "mặt đài"** (trùng áp phích Radio T3.6 là táp lô nhìn từ ghế lái). Vật 05 cụ thể chưa chốt:
  bản chính A = micro phòng thu + đèn ON AIR; B = băng cassette + J-card; C = loa phóng thanh (chủ repo chọn trên trang mẫu).
- Nền: **mỗi vật một chất liệu nền và một nguồn sáng khác nhau** (vữa + đèn tường · gạch men đen + neon · tranh in + đèn rọi · gỗ + nắng xiên · xốp tiêu âm + đèn ON AIR).
- Chữ: **giữ nguyên chữ hiện có** (`CHAPTER 0N`, tên chương, dòng phụ), đặt ngay trên vật. Chữ mới duy nhất: `OCEAN DR` (tên của vật ở dải 01; xoá được bằng một dòng).
- Động: một chi tiết riêng mỗi dải, lặp chậm (đèn tường hụt sáng · khung neon đèn chạy + chữ giật · đèn rọi thở · góc vé bật lên + dấu đục lỗ · đèn ON AIR thở).

### Quyết định cho T3.2 (2026-11-28; trả lời PLAN mục G cho T1.6/T3.2 + 2 câu bố cục, chủ repo chốt trước khi vẽ) — Player One → Safehouse
- Đồ vật: **giữ như T1.6** (terminal `npm run dev` didau, sticker "Works on my machine." + chim cánh cụt + sao, cà phê đen cốc sứ); **bỏ** `ISSUE CLOSED · WON'T FIX` và giờ `23:19` (chưa duyệt).
- Chi tiết cá nhân: **không**, giữ trung tính.
- Ngoài cửa sổ: **nhìn thẳng ra biển phía đông** (phòng ở khách sạn phía tây; không mặt trời, không dãy khách sạn lùi) để khác banner và HUD.
- Chữ **nằm trên đồ vật**: hook = chữ lớn trên tường, tiểu sử = tờ giấy ghim, thoại = giấy note + sticker trên bàn, thẻ tin nhắn trượt lên từ điện thoại. Không có cột chữ riêng.

### Quyết định cho T3.3 (2026-11-28; PLAN mục G không có câu cho T3.3, chủ repo chốt trước khi vẽ) — HUD
- Góc máy: **ngang, máy ở phía bãi biển nhìn về TÂY, chạy theo xe** (xe nhìn ngang hướng sang phải = về bắc, dãy khách sạn đối diện, khe phố cắt có mặt trời ở giữa khung). Bỏ góc cao 3/4 và góc thấp nhìn ngược xe.
- Kể chuyện: **xe chạy một mình**, không xe cảnh sát; mức truy nã chỉ nằm ở lớp HUD.
- Hàng icon bằng chứng: **mỗi icon một số liệu**: CCTV = ngày hoạt động · mặt = repo đụng tới · quần áo = repo công khai · xe = contribution năm · vũ khí = commit 30 ngày (mờ khi = 0).
- Minimap: **tròn kiểu GPS, nhà 3D** (hình dạng là lựa chọn của mình, REFERENCES H10 không xác minh). Mặc định mình tự đặt (chủ repo chưa phản đối): giữ dòng mục tiêu "Land N more commits to earn star N+1." (sửa số ít `commit`), bỏ chú thích công thức khỏi ảnh (vào alt text), sao kế tiếp nhấp nháy, 6 sao đạt tối đa thì đỏ (W2).

### Quyết định cho T3.4 (2026-11-28; trả lời PLAN mục G cho T3.4 + câu phân khung, chủ repo chốt trước khi vẽ) — Missions
- didau: hook **"Nobody picks. Everybody votes."**; bio **bản A** ("Hangout Planner. A shared room where the group suggests places, votes, and breaks ties in favour of whoever travels farthest. About 70,000 real venues across Ho Chi Minh City and Hanoi. No accounts.");
  hai câu thoại **"Anywhere is fine."** và **"Send the room code."**; ảnh chụp app: **trang chủ, bản đồ 3D TP.HCM** (chụp mới bằng Chrome headless trên dữ liệu sạch, không dùng ảnh có sẵn trong repo didau).
- Phân khung ba áp phích (không trùng nhau, không trùng mục khác): vibeKing = **tủ arcade chính diện, ngước lên**; didau = **bản đồ nhìn từ trên xuống, nắng ấm xiên cuối ngày**;
  Classified = **HẠ THẤP GÓC** (ngang tầm mắt, ngang mép bàn, bìa hồ sơ dựng nghiêng dưới đèn rọi gắt, phòng tối; dấu đóng xuống một lần), đổi khỏi "nhìn từ trên xuống" của STYLE mục 6 để khỏi trùng didau.

### Quyết định cho T3.5 (2026-11-28; trả lời PLAN mục G cho T3.5 + 4 câu khung, chủ repo chốt trước khi vẽ) — Loadout → vòng chọn vũ khí
- Ẩn dụ đồ vật: **C / C++ = cưa máy · PYTHON = dao đa năng kiểu Thụy Sĩ · TYPESCRIPT = súng ngắn có ống ngắm laser + chốt an toàn · LINUX = xà beng**. Giữ nguyên "SELECT YOUR WEAPON" + 4 tên + 4 chú thích đã duyệt.
- Cảnh nền mờ: **sân thượng khách sạn ban đêm** (khác banner/HUD: trên cao, ban đêm; khác Safehouse: ngoài trời). Bố cục: vòng ở giữa, 4 ô ở 4 GÓC vòng (chủ repo nói "4 hướng": mình hiểu là 4 góc để chú thích dồn hai bên; cần xác nhận), chú thích hai bên.
- Thêm hai nhãn tab **`WEAPONS / ITEMS`** (chữ mới, REFERENCES M-a). Hoạt ảnh: ô sáng lần lượt (16 s) + một chi tiết riêng mỗi vật.

### Quyết định cho T3.6 (2026-11-28; PLAN mục G không có câu cho T3.6, chủ repo chốt 4 câu trước khi vẽ) — Radio → mặt đài trong xe
- Góc máy: **ghế lái, nhìn qua kính chắn gió** (đúng STYLE mục 6). Mặt đài: **LCD phân đoạn + 3 nút preset** (không kim analog; "kim dò đài" của PLAN thay bằng vạch dò + con trỏ trong LCD).
- Ngoài kính: **đêm, cầu đắp qua vịnh** (khác banner/HUD chạng vạng, khác sân thượng Loadout). Chữ: **tên đài + 3 bài đều trên LCD, ba bài = ba nút preset** (nút đang phát sáng).
- Chữ MỚI: `P1 P2 P3`, `FM`, `ST` (nhãn máy) và `NOW PLAYING` (hook v2 "Now playing", in hoa trên LCD). `ON AIR` KHÔNG dùng (đã ở dải chương 05). Tên đài + 3 bài đọc thẳng từ `data/radio.json`.
- Mình tự thêm (chủ repo chưa phản đối): decal tên đài Pricedown trên dải che nắng; thông hương hình cọ treo ở gương; kính râm trên táp lô; sọc hồng + cam trên mui xe (xe chữ ký T1.2); xe ngược chiều chạy qua; máy lệch phải khỏi trục vô lăng để mặt đài nằm giữa khung.

### Quyết định cho T3.7 (2026-11-28; PLAN mục G không có câu cho T3.7, chủ repo trả lời 4 câu trước khi vẽ) — Chân trang
- Kiểu: **chữ cuộn lên, lặp** (khung t = 0 đọc được như bảng tĩnh). Cảnh nền: **Ocean Drive lúc đêm muộn**. Chữ: **danh đề kiểu "VAI … TÊN"**, chữ mới do mình đề xuất, phải duyệt từng dòng. Hoạt ảnh: **cuộn chữ + hạt phim nhẹ**. Cả bốn chọn phương án đề xuất.
- Ảnh rắn (nhánh `output`) là file ngoài, KHÔNG nhúng được vào SVG: tấm danh đề đặt NGAY TRÊN ảnh rắn trong README (hai ảnh 100% bề rộng).
### Quyết định cho T0.2 (2026-11-27) — chi tiết ở `docs/STYLE.md`
- Bảng màu **lai: trời trên lạnh, chân trời ấm**; bóng lạnh, nắng ấm.
- Xanh lá **chỉ làm màu phụ** (cọ, nước nông, pastel bạc hà, tiền mặt HUD); không có neon xanh lá.
- Mặt trời **lặn sau dãy khách sạn** (đúng địa lý). Góc máy chuẩn: nhìn về phía bắc, khách sạn bên trái, biển bên phải.
- Font neon: **Tilt Neon** (OFL, `tools/fonts/TiltNeon-Variable.ttf`), chỉ cho biển hiệu trong cảnh.
- **T0.2 được duyệt toàn bộ ("duyệt ổn", 27/11)**: bảng màu, halftone ô 5 px/34%, nét 3/2/1/0 px, góc máy nhìn về bắc, vật cho dải tiêu đề chương, khung bản đồ/bưu thiếp cho didau, kiểu Pricedown viền mực + bóng đổ.
- Chủ repo muốn chữ "đậm chất GTA hơn" → dùng **Pricedown** (Typodermic, tải từ DaFont) cho logo/tiêu đề/hook. Điều này thay luật cũ "giữ Anton" ở REFERENCES H1.
  Theo EULA: font chỉ nằm ở `tools/fonts/local/` (gitignore), **không commit, không dùng trong Actions**, mỗi chuỗi chữ là một path cố định. Chi tiết: STYLE.md mục 5.4.

## 3. Phản hồi của chủ repo về bản v1 (QUAN TRỌNG)
> "nhìn nó bị AI và không có chiều sâu gì cả. chưa được đầu tư gì, như kiểu làm qua loa."

Chẩn đoán của Claude (đồng ý với phản hồi):
1. **Bố cục là chồng thẻ giống nhau**: mọi mục là một hộp tối bo góc + viền hồng + tiêu đề số. Đúng kiểu template.
2. **Phẳng, không có lớp**: không tiền cảnh/hậu cảnh, không ánh sáng, không hạt phim, không texture.
3. **Nội dung là chữ chung chung Claude tự viết**, không có chi tiết thật của chủ repo (không câu chuyện, không sở thích thật, không ảnh/clip dự án thật).
4. **Còn chỗ trống chưa điền** (radio), thẻ CLASSIFIED là chỗ độn. (Cả hai đã xử lý ở v2, xem mục 6.)
5. Chữ HUD/UX đặt ngẫu hứng, không bám sát UI game thật.
6. Biểu tượng tech stack chỉ là chữ cái trong vòng tròn.

## 4. Nghiên cứu đã làm (kèm độ tin cậy)
**Xác minh được:**
- Rockstar giữ lại font **Pricedown**, minimap, sao truy nã, màn hình Wasted; có nút D-pad ẩn/hiện HUD
  (Stuart Petri qua TechRadar, được Leonida Bay trích lại — thứ cấp). https://leonidabay.com/en/blog/gta-6-hud-map
- Hội thoại điện thoại là **thẻ tin nhắn nổi** trên cảnh game, không phải màn hình điện thoại toàn khung.
  Đây là cách người viết SixCentral đọc video Extended Look, không phải Rockstar nói. https://sixcentral.co.uk/news/gta-6-hud-interface-explained
- Thanh trạng thái màu hồng/cyan/tím kèm biểu tượng; menu đồ có ô tròn
  (nguồn: cùng bài SixCentral, cách đọc của tác giả). Nhãn UI viết hoa, ngắn, thực dụng.
  **Đính chính (T0.1):** hai số tiền xếp chồng "15,150 / 700" nằm ở **màn trang bị**, không phải HUD ngoài phố. Xem `docs/REFERENCES.md` M3.

**Nghiên cứu sau phát hành (T0.1, 2026-11-27): xem `docs/REFERENCES.md`**. Mỗi điểm có link và độ tin cậy, kèm danh sách nguồn không đọc được
(IGN/Eurogamer chặn công cụ, GameSpot 403, Newswire chỉ có khung JS). Điểm mới đáng chú ý: lời dev Rockstar Stuart Petri qua TechRadar (Pricedown, minimap, sao, Wasted; HUD động),
6 sao có trạng thái rỗng/trắng/nhấp nháy/đỏ, icon bằng chứng dưới sao, cảnh sát không hiện trên minimap, MiMo không thuộc Ocean Drive, pastel là lớp sơn lại (Horowitz).
- Trang Rockstar `/VI/only-in-leonida`: mỗi nhân vật là một khối **ảnh nền + ảnh cắt tiền cảnh** (tên file `Hero_BG`/`Hero_FG`),
  một câu hook, đoạn tiểu sử ngôi thứ ba, vài **câu thoại trích dẫn**. Giọng khô, noir, ngắn.
  Ví dụ (công khai trên trang): "Another day in paradise, right?", "Viral videos. Viral hooks.", "Experience counts."
  Các URL `/cal`, `/boobie`, `/vice-city` trả cùng một tài liệu khi fetch (có thể do JS) — chưa chắc là trang riêng.
- Sao truy nã tối đa 6 sao (hướng dẫn bên thứ ba, chưa chắc).
- Màu trailer: hồng, cam, lavender, cyan; trailer 2 thêm xanh lá; kiến trúc Art Deco gắn với hồng (bài phân tích bên thứ ba).

**KHÔNG xác minh được (đừng khẳng định):** mã màu hex chính xác, hình học HUD (vị trí/độ mờ/viền), animation sao nhấp nháy,
tên đài radio trong game, app trên điện thoại, font logo. Dùng màu và font tự chọn (Anton + Barlow, bảng màu ở mục 6).

**Kỹ thuật README (suy luận, cần test trên repo thử):**
- `<picture>` với `prefers-color-scheme` để có bản sáng/tối. Chưa test.
- SVG qua `<img>` không chạy script, không tải font ngoài → chữ phải thành path (đang làm vậy). SMIL: đã thấy chạy OK trên Chrome khi xem file
  trực tiếp; **chưa xác nhận trên trang GitHub thật** — chủ repo cần kiểm tra bằng mắt.
- camo cache theo URL: sửa SVG xong mà ảnh cũ không đổi thì thêm `?v=2` vào URL trong README.
- Không có link bấm được bên trong SVG; link phải bọc `<a><img></a>` ở README. Vùng bấm riêng lẻ trong một ảnh là chưa hỗ trợ (chưa test image-map).
- Ý tưởng nổi bật trong cộng đồng: GIF/pixel pet phản ứng theo commit, rắn ăn contribution (đang có), ảnh dither động,
  đài nhạc Spotify tự commit, bài blog qua RSS. Mẫu "typing + capsule + stats + badge" xếp chồng = bị coi là template.

## 5. Kiến trúc hiện tại
```
README.md                 HTML thuần (div/img/table), ảnh tương đối assets/*.svg + ảnh rắn từ nhánh output
assets/*.svg              SINH RA TỰ ĐỘNG — đừng sửa tay. Hai nguồn (từ 28/11):
                            PHẦN TĨNH v3 (11 file README dùng + `poster-didau.svg`): dựng ở MÁY CHỦ REPO bằng `build_assets.py --static` rồi commit; Actions không đụng.
                            PHẦN ĐỘNG (`hud.svg` = HUD v3 từ 28/11): Actions dựng lại hằng ngày bằng `build_assets.py` (mặc định) = nền `data/hud-plate.webp` + lớp HUD theo số liệu.
tools/build_assets.py     Điều phối. Mặc định = chỉ phần động: `hud(stats)` đọc `data/hud-plate.webp` rồi gọi `art.hud_layer.compose(stats, plate)`. Chỉ cần fonttools + Barlow/Anton (OFL),
                          không Pricedown/numpy/Pillow/Chrome (đã kiểm 28/11: import `build_assets` trong venv chỉ có fonttools, `sys.modules` không có numpy/PIL; chạy được khi thiếu `tools/fonts/local/`).
                          `--static [--work DIR] [--only banner,chapters,profile,missions,loadout,radio]` = 12 SVG v3, import muộn thư viện tools/art/
                          (banner: `sample_t24.Maker` + `build_banner()`; dải: `chapters.build(STRIPS[k])`; còn lại `safehouse/arcade/atlas/dossier/loadout/radio.build()`).
                          Thiếu `tools/fonts/local/Pricedown Bl.otf` thì `--static` dừng mã 1 (không rơi về Anton). Cache mặc định `~/.cache/luchub-19/static`.
                          Hàm v2 `banner()`, `chapter()`, `poster()`, `loadout()` (và `figure_scene`/`dial_scene` trong props) còn trong code nhưng KHÔNG còn ai gọi (chủ repo quyết giữ/bỏ).
tools/art/                Thư viện vẽ (T0.3, tách nguyên văn từ build_assets): palette, geom, text (fontTools → path), sky, street, palm, car, props.
                          Chưa có deco/neon (thuộc T1.x). Import tương đối; chạy `python3 tools/build_assets.py` như cũ.
                          T0.4 thêm: `scene.py` (Scene 4 lượt col/sh/em/ln), `post.py` (bloom, halftone, viền mực raster, quang sai, LUT 3D, vignette, grain),
                          `render.py` (Chrome 2× song song, xuất WebP/JPEG theo ngân sách, nhúng base64, tile grain), `trial_t04.py` (sinh `lab/t04-pipeline/`).
                          Cần venv có fonttools + pillow + numpy; chưa nối vào build_assets (banner v3 sẽ dùng ở T2.3).
                          T1.1 thêm: `deco.py` (bộ sinh mặt tiền Art Deco, `Deco` + `facade()`, trả `Info` có điểm neo/chữ neon/cửa sổ cho hoạt ảnh),
                          `sample_t11.py` (sinh `docs/style/t11-deco.jpg`).
                          T1.2 thêm vào `car.py` (dưới hàm v2 `wheel`/`car`, giữ nguyên từng byte): `Car` + `sports_car()` trả `CarInfo`
                          (bánh, mắt đèn, đèn hậu, điểm neo), `car.defs()` (tiền tố `cr-`), `wheel_period()`; `sample_t12.py` (sinh `docs/style/t12-car.jpg`, `--anim` ra SVG động). `palette.py` có thêm bảng v3 (STYLE mục 1) + `tones()`, `LAYERS`; DEEP v3 tên là `SH_DEEP`.
                          T1.3 thêm vào `palm.py` (dưới hàm v2 `palm`, giữ nguyên): `Palm` + `palm_tree()` trả `PalmInfo` (3 loài coconut/royal/dwarf, 3 mức chi tiết theo `layer`,
                          viền nắng + viền neon `env`, SMIL 3 tầng cây/tán/tàu lá, `sway_t` dựng khung tĩnh); `sample_t13.py` (sinh `docs/style/t13-palm.jpg`, `--anim` ra SVG động).
                          T1.4 thêm: `neon.py` (`Sign`/`Line` + `sign()`, `icon()`, `frame()`; ống = lõi + thân + 3 quầng, raceway, trụ kẹp, boot điện cực, dây, biến áp, giá blade;
                          timeline nhấp nháy `TL` dùng chung cho khung tĩnh `t=` và SMIL `anim=True`; `glow=` theo ánh sáng nền), `sample_t14.py` (sinh `docs/style/t14-neon.jpg`, `--anim` ra SVG động).
                          Font mới: `tools/fonts/Neonderthaw-Regular.ttf` (OFL). `deco.py` CHƯA gọi `neon.py` (biển tối thiểu của T1.1 giữ nguyên để không đổi ảnh đã duyệt): nối ở T2.3 hoặc khi chủ repo yêu cầu.
                          T1.5 thêm: `sky.py` (dưới hàm v2 `clouds`/`birds`, giữ nguyên từng byte): `dome()` vòm trời lai + tham số `tod` (late/dusk/night, đêm có sao), `sun()` mặt trời dẹt có dải khói + chìm dưới chân trời,
                          `cumulus()` tháp mây (vành sáng dưới-trái, thân tím, halftone, viền mực theo lớp, `drift=` cho SMIL), `streaks()`, `gull()`, `pelican()` (4 tư thế, vỗ cánh SMIL, đậu);
                          `shore.py` (mới): `sea()` (hàng sóng theo phối cảnh + vệt phản chiếu neon, `t=` khung tĩnh hoặc SMIL, `parts=` tách raster/vector), `sand()` (mô cát, dấu chân, dép, cỏ đụn), `lifeguard()` (3 dáng `box|gable|hex`, 3 mức chi tiết), `pier()`, `fisherman()`;
                          `street.py` (dưới hàm v2 `skyline`/`lamp`, giữ nguyên): `ground()` (vỉa hè + bó vỉa + đường), `deco_lamp()` (đèn chập chờn tuỳ chọn, trả điểm đậu), `person()`/`couple()`/`skater()` (bóng đổ toả ra xa đèn), `far_towers()`;
                          `sample_t15.py` (sinh `docs/style/t15-sky-sea-street.jpg`, `--anim` ra SVG động). Palette không đổi (dùng lại v3); `PELICAN` (#2A1E4A) nằm ở `sky.py`.
                          T1.6 thêm: `desk.py` (khung chung: `_D` bộ vẽ cục bộ, `Cam`/`Proj`/`Box` chiếu song song cho vật phẳng 3D; `desk_top()` mặt bàn, `desk_lamp()`, `mug()` (5 biến thể style, khói SMIL, vành khô, vệt chảy, mẻ),
                          `headphones()` (stand/lying/hang), `phone()` (flat/lean/down, màn hình = phép afin) + `message_card()` (thẻ tin nhắn UI phẳng, dùng lại ở T3.2), `plant()` (snake/pothos/jar), `cable()`/`charger()`/`cable_coil()`, `sticky_note()`);
                          `laptop.py` (laptop khối 3D xoay tự do: `laptop(yaw, pitch, open_, screen, art)`, terminal mono thật (Space Mono), bàn phím, 3 bố cục sticker `sticker_*`);
                          `blinds.py` (`window()` cửa sổ Deco + rèm lá sách + phố neon ngoài cửa, `blind_light()` sọc neon/bóng đổ lên vùng bất kỳ, có mặt nạ tắt dần);
                          `sample_t16.py` (sinh `docs/style/t16-safehouse.jpg`, `--anim` ra SVG động: khói + sọc neon thở). Font mới: `tools/fonts/SpaceMono-Regular.ttf` (OFL, từ google/fonts). Tham số `lamp=-1|1` lật hướng đèn bàn cho mọi vật.
                          T2.2 thêm: `logo.py` (`Logo` + `logo(s, cx, top, width)` trả `LogoInfo` có bbox/mặt trời; `Logo.parts` bóc lớp cho trang mẫu), `sample_t22.py` (sinh `docs/style/t22-logo.jpg`).
                          T2.3 thêm: `persp.py` (`Cam` máy quay 1 điểm tụ, `homography`, `Job`/`render_jobs` render song song + tách alpha bằng nền đen/trắng + cache theo nội dung SVG,
                          `warp` bẻ lớp raster theo homography có lọc chống răng cưa theo mức co, `Canvas` ghép premultiplied cả 4 lượt col/sh/em/ln rồi mới hậu kỳ một lần);
                          `car3d.py` (`RearCar` + `rear_car(s, cam, spec)` xe chữ ký nhìn từ sau dựng bằng đa giác 3D chiếu, `beams()`, `far_oncoming()`);
                          `ocean.py` (cảnh banner: `buildings()`, `build()` trả danh sách lớp + thứ tự ghép, `compose()`; toạ độ thế giới mét, xem docstring);
                          `sample_t23.py` (sinh `docs/style/t23-banner.jpg` + `-sheet.jpg`; `--svg out.svg` ra SVG tĩnh nền WebP 1.5× + tagline path; `--keep DIR` giữ cache render).
                          T2.4 thêm: `anim.py` (`Stage` cache lớp theo nội dung SVG + cache lớp bẻ phối cảnh; `diff_rgba` tách sprite alpha từ HIỆU hai khung đã hậu kỳ; `crop`, `encode_rgba`, `image_el`, `frame_png` chụp SVG ở mốc t bằng setCurrentTime),
                          `sample_t24.py` (sinh `docs/style/t24-banner.svg` + `t24-frames.jpg`; `build_banner(mk)` tách từ `main()` ngày 28/11 để `build_assets --static` gọi lại). Sửa thêm `ocean.build(skip=, sky_key=, sign_state=, win_on=, cloud_only=)` + `build_sky()` và chế độ `Line.mode="off"` trong `neon.py`: chỉ THÊM tham số, đầu ra mặc định giống từng byte bản T2.3 (đã so SVG 17 lớp).
                          T3.1 thêm: `chapters.py` (`Strip`, `STRIPS` 01–05, `ALTS` 05B/05C; mỗi dải = hàm `draw_0N(s)` vẽ vào `Scene(raster_ink=True)` trả `Parts(defs, overlay, ui, odefs, notes)`;
                          `render_plate()` render khung 830×320 rồi cắt 104 (Chrome headless sai khung thấp) + hậu kỳ; `build()` chọn chất lượng WebP để cả SVG ≤ 58 KB),
                          `sample_t31.py` (sinh `docs/style/t31/h-0N.svg` + `docs/style/t31-chapters.jpg`). `render.embed_svg` thêm tham số `grain_size` (mặc định 128, đầu ra cũ không đổi).
                          T3.2 thêm: `safehouse.py` (`sea_view()` cảnh ngoài cửa nhìn ra biển phía đông, `pinned_sheet()`, `sticker_sheet()`, `draw_plate()`, `overlay()` SMIL, `ui()` chữ, `build()`;
                          `Glyphs` dựng chữ Barlow bằng `<use>` mỗi glyph một path, CHỈ cho font OFL, Pricedown vẫn một path mỗi chuỗi), `sample_t32.py` (sinh `docs/style/t32/poster-profile.svg` + `docs/style/t32-safehouse.jpg`).
                          Chỉ THÊM tham số, mặc định giữ đầu ra cũ: `laptop.sticker_label(fine=)`, `laptop.laptop(cursor=, clock=)` (+ `Info.extra` screen_mat/term_origin/cursor), `laptop.terminal(cursor=)` trả toạ độ con trỏ,
                          `desk.phone(clock=)`, `desk.sticky_note(size=)`, `blinds.window(view=callable)`.
                          T3.3 thêm: `hud3.py` (NỀN cảnh phố ngang, `render_plate()` cần Chrome + numpy, chạy ở máy chủ repo; hằng `SUN_X/BASE/CAR_*` ở đầu file) và `hud_layer.py` (lớp HUD vector + `compose(stats, plate_bytes)`;
                          CHỈ cần fontTools + Barlow/Anton, đã kiểm không import numpy/Pillow/Chrome nên GitHub Actions chạy được (ĐÃ NỐI vào `build_assets.hud()` ngày 28/11); có `Glyphs` `<use>` riêng để khỏi kéo `safehouse.py`), `sample_t33.py` (sinh `docs/style/t33/hud.svg`, `hud-plate.webp` + `docs/style/t33-hud.jpg`).
                          T3.4 thêm: `missions.py` (dùng chung: `Cam3` máy quay pinhole thật hướng bất kỳ → ngước lên / nhìn xuống / ngang mép bàn, `affine`/`matrix` đặt khung phẳng lên mặt 3D, `poly`, `kicker`, `chip`; hệ số ma trận dùng `nf` 5 chữ số vì `geom.n` chỉ 1 chữ số thập phân),
                          `arcade.py` (vibeKing: tủ arcade dựng bằng đa giác 3D, màn hình = 3 ảnh chụp luân phiên ở lớp vector), `atlas.py` (didau: bản đồ giấy gấp + ghim/dây/cờ SMIL + ảnh in app), `dossier.py` (Classified: bìa hồ sơ 3D, nón sáng, dấu giáng xuống),
                          `sample_t34.py` (sinh `docs/style/t34/{vibeking,didau,classified}.svg` + `docs/style/t34-missions.jpg`). Ảnh nguồn mới: `tools/shots/didau-room.jpg`. Cả ba chỉ cần fonttools + Barlow/Pricedown ở máy chủ repo (không nối Actions: không có số liệu động).
                          T3.5 thêm: `loadout.py` (nền sân thượng ban đêm mờ + vòng elip 4 ô + 4 đồ vật vẽ bằng khối `solid()` = tô + liềm bóng + liềm viền sáng bằng mask "thân trừ thân dịch về phía nguồn sáng" + nét mực;
                          overlay SMIL: ô sáng, kim lõi, xích cưa, lưỡi dao bật, tia laser, ánh kim xà beng, biển hiệu chập chờn), `sample_t35.py` (sinh `docs/style/t35/loadout.svg` + `docs/style/t35-loadout.jpg`). Chỉ cần fonttools + Barlow/Pricedown ở máy chủ repo (không nối Actions: không có số liệu động).
                          T3.6 thêm: `radio.py` (cảnh ghế lái ban đêm: ngoài kính = trời + vịnh + nhà cao xa + cầu đắp bokeh (hàm `prj` chiếu camera cao 1 m, f = 495), mưa trên kính, mui xe + đèn pha lật + sọc, dải che nắng, gương + thông hương, cột A, táp lô, cụm đồng hồ, vô lăng, mặt đài, kính râm;
                          overlay SMIL: LCD (chữ chạy, đổi bài, EQ, vạch dò + con trỏ), nút preset sáng, trục cuốn băng, kim đồng hồ, đèn check chập chờn, thông hương lắc, xe ngược chiều qua `<mask>` kính; chu kỳ = 6 s × số bài; chữ LCD + nhãn Barlow qua `Glyphs`, decal Pricedown một path),
                          `sample_t36.py` (sinh `docs/style/t36/radio.svg` + `docs/style/t36-radio.jpg`). Chỉ cần fonttools + pillow + numpy + Chrome ở máy chủ repo (đọc `data/radio.json`; chưa nối Actions vì Pricedown không chạy ở CI: nếu muốn bài tự cập nhật theo json phải bỏ decal Pricedown hoặc dựng lại ở máy chủ repo).
tools/fetch_stats.py      GraphQL → data/stats.json (commit 30 ngày, ngày hoạt động, đóng góp năm)
tools/preview.py          Bảng ảnh cục bộ bằng Chrome headless: mỗi mốc SMIL một cột khổ 390 px, nền trắng (`--dark` cho nền tối)
tools/budget.py           Kiểm dung lượng: cả trang ≤ 5 MB, banner ≤ 1 MB (thoát mã 1 nếu vượt). Chỉ thư viện chuẩn
tools/fonts/              Anton (tiêu đề), Barlow Regular/SemiBold/Bold (chữ nhỏ). Giấy phép OFL kèm theo.
data/stats.json           Số liệu (Actions ghi đè mỗi ngày)
data/hud-plate.webp       Nền HUD v3 (cảnh phố, 1245×510, 211 KB), KHÔNG đổi theo số liệu. Dựng ở máy chủ repo bằng `sample_t33.py` (hud3.render_plate), commit tay; đổi nền thì commit file này, workflow có `paths` để dựng lại hud.
data/radio.json           Danh sách bài radio (bài thật do chủ repo chọn)
tools/shots/*.jpg         Ảnh chụp thật của vibeKing (nhúng base64 vào SVG). KHÔNG đưa ảnh desktop đầy đủ vào đây
.github/workflows/update.yml   Cron 03:17 UTC: fetch + build + commit; job snake → nhánh `output`
CLAUDE.md                 Luật cho AI trong repo này
```
Chạy cục bộ (máy không có fontTools sẵn):
```
python3 -m venv /tmp/v && /tmp/v/bin/pip install fonttools pillow numpy
cd ~/linktink/luchub-19
python3 tools/fetch_stats.py luchub-19          # dùng `gh auth token`
/tmp/v/bin/python tools/build_assets.py         # phần động (hud.svg), giống Actions
CHROME=google-chrome-stable /tmp/v/bin/python tools/build_assets.py --static   # phần tĩnh v3, ~10 phút lần đầu (banner ~8 phút), có cache
python3 tools/preview.py 0,2.4,6,12 /tmp/preview.png   # bảng 4 mốc, khổ 390px, nền trắng (xem bằng Read)
python3 tools/budget.py                        # kiểm ngân sách: cả trang ≤ 5 MB, banner ≤ 1 MB
```
`preview.py` gọi cứng `google-chrome`; máy chủ repo chỉ có `google-chrome-stable` → đặt một symlink tên `google-chrome` vào PATH tạm khi chạy.
Sửa `data/radio.json` thì phải chạy lại `--static --only radio` ở máy chủ repo (radio v3 có decal Pricedown nên là asset tĩnh; trigger `paths: data/radio.json` của workflow giờ chỉ dựng lại hud; `paths` có thêm `data/hud-plate.webp`).
Lưu ý khi chạy Actions: số liệu Actions (GITHUB_TOKEN) có thể lệch số cục bộ vì quyền xem đóng góp riêng tư khác nhau;
sau mỗi lần push, Actions sẽ ghi đè `assets/hud.svg` — luôn `git pull --rebase` trước khi push.
Workflow có `concurrency` để hai lượt chạy không tranh nhánh `output`/`main`.

## 6. Hiện trạng (cập nhật 2026-11-29)
**Trên GitHub (`origin/main` = `18c3d39` (+ commit ghi dòng này), đã push 29/11):** 12 SVG v3 trong `assets/` (ghi đè đúng tên v2; `poster-didau.svg` là file mới) + HUD v3 do Actions dựng hằng ngày (nền `data/hud-plate.webp` + `hud_layer.compose`).
Dung lượng đo 29/11: `assets/*.svg` tổng 3 625 493 B (3,46 MiB, ngân sách ≤ 5 MB), banner 924 705 B (903 KiB, ngân sách ≤ 1 MiB): đạt.
**README (commit 29/11, đã push):** `?v=3` trên 13 ảnh, alt mới theo từng áp phích, link didau (Mission 02), Classified → "Mission 03". `tools/budget.py` (đã cắt `?v=`/`#`) đo 29/11: tổng 3 544,5 KB, đạt.
Chưa vào `assets/`: chân trang T3.7 (xem mục 8).

| File (v3, dựng bằng `--static`, trừ `hud.svg`) | Nguồn đã duyệt | Dung lượng |
|---|---|---|
| `banner.svg` | T2.4 (Ocean Drive nhìn bắc, xe co + dịch về điểm tụ) | 903 KB |
| `h-profile` / `h-status` / `h-missions` / `h-loadout` / `h-radio.svg` | T3.1 dải 01–05 (05 = bản A micro + ON AIR) | 55–57 KB mỗi dải |
| `poster-profile.svg` | T3.2 Safehouse | 378 KB |
| `poster-vibeking.svg` / `poster-didau.svg` / `poster-classified.svg` | T3.4 (MISSION 01 / 02 / 03) | 420 / 388 / 285 KB |
| `loadout.svg` | T3.5 vòng chọn vũ khí, 4 góc | 271 KB |
| `poster-radio.svg` | T3.6 mặt đài trong xe | 280 KB |
| `hud.svg` | T3.3 HUD v3 (Actions hằng ngày) | 333 KB |

Kiểm 28/11 khi nối asset: khung t = 0 và t = 5 so với `docs/style/t*/` khớp tuyệt đối (10 file); banner sai số TB 1.3/255 (nhiễu mã hoá); `preview.py` nền sáng/tối hiển thị đúng.
Bản v2 cũ: `git show 9a1aa20:assets/<file>`; bảng mô tả v2 nằm ở `docs/archive/HANDOFF-v3-notes.md`.

**Chữ ĐÃ được chủ repo duyệt nguyên văn (2026-11-27) — đừng đổi nếu không được yêu cầu:**
hook hồ sơ "Wants clean code. The bugs have other plans.", thoại "Works on my machine." / "One more commit.", thẻ tin nhắn "Find me on GitHub. Messages answered at the speed of a compile.",
bio hồ sơ, bio vibeKing + thoại "Kill the medic first." / "Insert coin.", Classified ("Clearance required", "Some missions never make the credits."), 3 tagline banner, "SELECT YOUR WEAPON" + 4 chú thích loadout, tên đài "LUCHUB FM 19.11".
Hook "Hold the last line" lấy từ menu game vibeKing.

**Ghi chú kỹ thuật đã rút ra:**
- Ảnh chụp vibeKing: build game (raylib 5.5, CMake) trong thư mục tạm, chạy `HOME=<tạm> xvfb-run -a -s "-screen 0 1280x720x24" space_invaders --scene=combat|boss|menu --capture=out.png --capture-frame=240 --lang=en --quality=high`.
  Đây là cảnh trình diễn dựng sẵn, không phải ván chơi thật (README đã ghi chú). Sprite Kenney CC0. Máy cần `xvfb` (đã cài).
- Kích thước ảnh gốc khai báo trong `SHOT_DIMS` (build_assets.py); thêm ảnh mới phải thêm vào đó. Ảnh nhúng ≈ 50–70KB mỗi cái; tránh nhúng cùng ảnh hai lần ở độ phân giải đầy đủ.
- Bio hồ sơ chỉ dựa trên repo công khai: vibeKing (raylib), didau (Hangout Planner), sway-ultricing (SwayFX rice, shell tự viết), dsa-web1.0 (StudyOS).
- Đã bỏ vì không có căn cứ công khai: "Rust" (suy ra từ repo riêng tư), "Bots, sockets" (ám chỉ repo riêng tư), biển neon trên mái nhà (bị che hết, không đọc được).
- Script patch dùng `sed s#SCR#...#` từng làm hỏng chữ `TYPESCRIPT`; dùng placeholder không trùng chữ trong nội dung.
- Bảng màu tự chọn (không phải màu chính thức của game): PINK #FF3E8A, HOT #FF5C7A, ORANGE #FF9A3C, GOLD #FFD35A, PURPLE #7B3FE4, CYAN #35E6D8, nền #140729 / #0B0320.
- Khi chụp màn hình desktop thật: **luôn làm sạch và xem lại ảnh trước khi commit** (lần chụp đầu để lộ Discord, Firefox, cửa sổ làm việc nên đã xóa). Quy trình dùng được: `wmctrl -k on` → mở kitty sạch chạy `fastfetch --structure ...` (bỏ LocalIp/Host/Terminal)
  → `gnome-screenshot -f` → `wmctrl -k off`; che chi tiết riêng tư bằng `ffmpeg delogo` (tên thành phố của widget thời tiết, số tin chưa đọc Discord). Không đưa ảnh đầy đủ (có `user@hostname`, phần cứng) vào repo. Cửa sổ Cloudflare One Client tự ẩn khi mất focus.

## 7. Câu hỏi MỞ cho chủ repo
- Bộ đếm lượt xem: có chấp nhận một dịch vụ ngoài không? (chưa làm)
- Rice chính ở laptop: mô tả đúng là gì (WM/compositor, shell, điểm đặc biệt)? `sway-ultricing` chỉ là một phần.
- `sway-ultricing` và `dsa-web1.0` có làm thành mission/áp phích không? (chưa làm; `didau` đã làm)
- Giới thiệu bản thân sâu hơn (đang học/làm gì, vài điều ít ai đoán ra) — chỉ viết khi chủ repo cung cấp.

## 8. Việc còn lại
Ghi chú chi tiết T0.0–T3.7 + nối asset v3 + HUD v3 (nguyên văn, kể cả điểm yếu từng áp phích): **`docs/archive/HANDOFF-v3-notes.md`**. Quyết định của chủ repo: mục 2. Kế hoạch gốc: `docs/PLAN-v3.md`.

**Trạng thái PLAN-v3 (29/11):** T0.0–T3.6 xong, chủ repo đã duyệt ("duyệt hết", 27–28/11); asset v3 + HUD v3 đã nối và đã push. T3.7 chờ duyệt. T4.1 còn (3). T4.2 xem dưới. T4.3 xong (29/11).

**T4.2 — chủ repo xem trên GitHub thật (desktop + app mobile):** @@T42_RESULT@@

**Còn phải xem trên GitHub thật** (kỹ thuật SMIL/SVG mới hơn bản T0.4 đã xác nhận; điền kết quả T4.2 vào đây): `<animate>` con của `<image>` + `animateTransform` trên sprite WebP + `calcMode="discrete"` cho clipPath (banner); `animate points`, `filter` blur trên `<use>`, `calcMode="spline"` (dải chương);
chữ Barlow dạng `<use>` glyph (Safehouse, HUD, chân trang); `stroke-dashoffset` + `pathLength`, `feDisplacementMap`, `feColorMatrix`+`feBlend` (didau, Classified); `<mask>` bao `animate cx/cy/r`, `clip-path` nhóm chạy chữ (Radio); `animateTransform rotate` nhiều đoạn có `keySplines` (Loadout). Cần kiểm cả nền sáng và app mobile.

**T3.7 chân trang — xong code, CHỜ DUYỆT, chưa commit** (file chưa theo dõi: `tools/art/credits.py`, `tools/art/sample_t37.py`, `docs/style/t37/credits.svg` 146 KB, `docs/style/t37-credits.jpg`; quyết định ở mục 2).
Chưa nối `assets/credits.svg`, `build_assets.py --static`, README. Chạy lại: `curl -sL https://raw.githubusercontent.com/luchub-19/luchub-19/output/github-snake.svg -o snake.svg` rồi `CHROME=google-chrome-stable <venv>/bin/python tools/art/sample_t37.py --snake snake.svg [--work DIR]` (~25 s).
Chữ MỚI chưa duyệt (danh đề kiểu "vai … tên", "NO COMMITS WERE HARMED IN THE MAKING OF THIS PROFILE", "THANKS FOR PLAYING", "A PRODUCTION BY", 7 hàng vai: danh sách đầy đủ ở mục 06 trang duyệt và trong archive).
Câu cho chủ repo: (1) duyệt/bỏ từng dòng chữ mới; (2) tốc độ cuộn + dừng; (3) thêm xe đậu/người đi bộ hay giữ vắng; (4) giữ dòng `<sub>` fan-made bằng chữ thật dưới ảnh (khuyến nghị: chữ trong ảnh chỉ ≈ 7 px trên mobile); (5) hạt phim động có nặng CPU không; (6) màu ô trống ảnh rắn; (7) nối ngay trên ảnh rắn.

**T4.1 — dở:** (1) README `?v=3`/alt/didau/Mission 03: xong, đã commit 29/11; (2) `tools/budget.py` cắt `?v=N`/`#anchor`: xong, đạt ngân sách;
(3) alt text và preview 390 px/nền sáng cho bản v3 chưa có ghi nhận trọn vẹn ngoài kiểm 28/11 (mục 6).

**Bẫy kỹ thuật còn giá trị** (rút từ ghi chú cũ):
- Lớp SMIL/overlay luôn nằm TRÊN nền raster → vật động không được bị vật tĩnh che; muốn che phải tách sprite/lớp (`anim.py`: sprite = hiệu hai khung đã hậu kỳ). Banner: thứ tự cố định mây < mặt nạ < cọ xa < xe < cọ gần.
- Chrome headless vẽ sai khung thấp (~112 px ra gần đen): render khung ≥ 320 px rồi cắt. Dùng `google-chrome-stable`; `preview.py` cần symlink `google-chrome`.
- SMIL `values`/`keyTimes` phải có mốc đầu 0 và cuối 1, sai thì trình duyệt bỏ cả animation.
- Pricedown (EULA): chỉ ở `tools/fonts/local/`, không commit, không dùng trong Actions, một path mỗi chuỗi, không bộ glyph rời. Barlow/Anton (OFL) có thể dùng `Glyphs` `<use>`; mỗi cỡ chữ thêm một bộ glyph vào `<defs>` (giữ ≤ 2 cỡ).
- `hud_layer.G` là biến module, cộng dồn glyph mỗi lần `compose()`: thử nhiều bộ số liệu thì mỗi bộ một tiến trình.
- `Cam3` (missions.py) cần điểm có độ sâu dương: đừng đặt vật sau máy quay. `geom.n` chỉ 1 chữ số thập phân → hệ số ma trận dùng `nf` 5 chữ số.
- `Scene(raster_ink=True)`: nét tối không vào lớp màu (màu ống/tay cầm phải sáng hơn lum .25); vòng nhỏ r < 5 bị nét mực làm đặc; nét song mảnh thành vệt lem.
- Neon: `neon.sign` ở k ≈ 0.5 bị raceway che chữ (dùng chữ hộp đèn); biển cần panel tối phía sau; biển blade vẽ chính diện.
- Ảnh didau lấy bằng Chrome headless swiftshader (EGL mesa, không đụng dGPU) từ https://didau-omega.vercel.app; không dùng dải scooter chân trang (tên nhân vật của bên thứ ba).
- Ngân sách: banner ≤ 1 MiB (chừa chỗ SMIL), mỗi áp phích ≈ 270–430 KB, dải chương ≤ 60 KB. `car3d` sinh id gradient có `id()` nên SVG xe khác nhau mỗi lần chạy (vô hại).
- Sửa ảnh mà trang vẫn hiện bản cũ: thêm/tăng `?v=N` vào URL ảnh trong README (camo cache).

**Điểm yếu đã biết (chi tiết từng task ở archive):** chữ nhỏ ở 390 px thành kết cấu (dòng phụ dải chương ≈ 6 px, chú thích Loadout ≈ 7 px, LCD Radio ≈ 8 px, marquee vibeKing ≈ 12 px, terminal Safehouse); sprite xe/cọ banner hơi mềm khi phóng; xe HUD nhỏ (200 px);
vibeKing nền tối; cưa máy là vật yếu nhất của Loadout; cabin Radio tối + cảnh ngoài mờ; Classified nón sáng ít rõ; ảnh in didau là thẻ phòng mẫu (trang chủ didau thật không có bản đồ 3D); chip "TYPESCRIPT · REALTIME" là chữ mới.

**Việc treo khác:**
- `docs/STYLE.md` mục 6 còn ghi xe "chạy sang phải"; T2.4 làm "co + dịch về điểm tụ" và chủ repo đã chốt (28/11): STYLE chưa sửa.
- Code v2 không ai gọi: `build_assets.banner/chapter/poster/loadout` (+ `status_bar`), `props.figure_scene/dial_scene`; asset v2 chỉ còn trong git. Chủ repo quyết giữ hay bỏ.
- Ảnh rắn (nhánh `output`, job snake trong `update.yml`) có nền TRONG SUỐT và ô trống `#2A1160` gần như mất trên GitHub tối: chưa sửa.
- Sửa `data/radio.json` thì chạy lại `--static --only radio` ở máy chủ repo (decal Pricedown, Actions không dựng được).
- REFERENCES còn yếu: chưa có toàn văn review IGN/Eurogamer/GameSpot. Nếu chủ repo dán đoạn về HUD/điện thoại thì nâng độ tin cậy. Chưa xem được nội dung ảnh "Vice City Postcard" (chủ repo mở tay, không tải vào repo).
- **Chương Safehouse (rice chính) — CHỜ.** Rice chính nằm ở laptop, nhiều lớp, chưa có repo chính thức; ảnh thật chưa có. Một lần đã đưa áp phích từ PC (Mint LTS, ít tùy biến) lên với câu "rebuilt by hand" → sai, đã gỡ. Đừng đưa lại ảnh PC này.
  Chỉ làm khi có (a) ảnh thật đã làm sạch từ laptop và (b) chủ repo mô tả. Không link `sway-ultricing` như thể nó là toàn bộ rice; không link repo `rice` (riêng tư).
- Nếu GitHub không hiển thị tốt SMIL/mix: phương án dự phòng là xuất GIF hoặc ảnh tĩnh cho phần quan trọng (chưa làm).
