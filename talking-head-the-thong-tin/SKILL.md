---
name: talking-head-the-thong-tin
description: Dựng video dọc 35–50s em Mạnh đứng nói một mạch, thẻ thông tin bật đúng chữ đang nói, phụ đề 2 tầng trắng + vàng, kết bằng poster trên nền mờ và lời mời Zalo.
---

# Talking-head + thẻ thông tin bật theo lời

Công thức học từ một video mẫu 42s (kênh khác, quảng bá lớp chia sẻ cho sales), phân tích ngày 09/12/2026: `phan-tich-video-mau/phan-tich_talking-head-the-thong-tin.md` + `storyboard_2-5s.jpg` trong thư mục dự án. Chỉ học cấu trúc và phong cách. Không dùng lại hình, tên người, logo, poster, nhạc hay chữ của video mẫu.

Người dùng là đạo diễn. Claude viết kịch bản nháp, bảng thẻ, spec, chạy công cụ, kiểm tra và giao file. Luôn trả lời bằng tiếng Việt, không bắt người dùng gõ lệnh.

## 1. Mục tiêu
Một video 35–50s, một người (em Mạnh) đứng nói trước máy, **không cần B-roll**, mà vẫn giữ mắt người xem nhờ:
- 2 con số uy tín trong 3 giây đầu,
- cứ 1–2s có một thẻ thông tin hoặc một cụm từ khóa mới bật lên đúng lúc nói,
- câu chuyện uy tín → nỗi đau chung → cú lật → lời mời → kêu gọi chỉ tay xuống,
- kết bằng poster sự kiện hoặc chính sách trên nền mờ.

Dùng cho: mời đi sự kiện xem dự án, giới thiệu chính sách mới, "vì sao chọn em Mạnh", trả lời một nỗi lo của khách.
Không dùng: video nhiều B-roll, nói tới đâu hiện hình tới đó (theo **skill2**); dựng clip có ảnh phối cảnh tông xanh (theo **skill3**); flycam, tiến độ (theo **chu-dong-video-flycam**); talking-head đơn giản chỉ cắt và phụ đề (`style_edit.py` trong **skill1**).

## 2. Luật cố định
- Thương hiệu, file, nội dung, Whisper, nơi chạy: **theo skill1 mục 2, 5, 6**. Tóm tắt: chữ ký MẠNH MAY MẮN · VINH PHÚ LAND, SĐT/Zalo 0799.099.729, xưng "em Mạnh", gọi "anh chị"; màu trắng, vàng `#FFC93C`, navy `#0E1E3D`; Montserrat Black cho số và chữ lớn, Be Vietnam Pro cho chữ phụ; không bịa số liệu, mỗi con số có nguồn trong `_note`; không xóa, không ghi đè file.
- Không làm đẹp mặt, không đổi giọng, không giọng AI. Chỉ cắt, đổi khung, chỉnh màu, lọc ồn, chỉnh âm lượng.
- Hiệu ứng xuất hiện của thẻ **xen kẽ**: hai thẻ liền nhau không cùng kiểu vào (yêu cầu 05/12/2026).
- Mỗi lần giao có nhạc nền lấy từ `references/`: nhắc bản quyền 1–2 câu như skill1.

## 3. Khung kịch bản (6 phần, ~45s)
| Phần | Giây | Mục đích | Mẫu lời cho em Mạnh | Thẻ |
|---|---|---|---|---|
| 1. Hook uy tín | 0–4 | 2 con số trong 3s đầu | "Với [số] năm theo Vinhomes và [số] khách đã đi xem Saigon Park cùng em…" | thẻ đếm số + thẻ thứ hai |
| 2. Cầu nối | 4–8 | mở vòng lặp | "Nhưng điều em nghe nhiều nhất từ anh chị là…" | thẻ số hoặc ghim địa điểm |
| 3. Nỗi đau chung | 8–20 | khách thấy mình trong đó | liệt kê 3 nỗi lo có thật của khách (giá, pháp lý, đi xa xem nhà…) | danh sách 3 dòng bật lần lượt, kết thẻ đỏ ✕ |
| 4. Cú lật | 20–24 | giải pháp | "Nhưng ở [sự kiện/chính sách] này, anh chị…" | thẻ vàng ✓ |
| 5. Lời mời | 24–37 | cụ thể: gì, ở đâu, khi nào, chi phí | tên sự kiện, ngày, địa điểm, "hoàn toàn miễn phí", "đưa rước tận nơi" | chip quà, ghim, ô ngày bật từng ô |
| 6. Kêu gọi | 37–45 | hành động | "Anh chị xem lịch ngay dưới đây, nhắn Zalo em Mạnh giữ chỗ nha!" + chỉ tay xuống, vẫy | nền mờ + poster trượt lên + LIÊN HỆ EM MẠNH, 0799.099.729, nút NHẮN ZALO EM MẠNH |

Ví dụ chỉ dùng sự thật đã có trong tài liệu của người dùng (kiểm tra còn hiệu lực trước khi dùng): "nhà phố 1 trệt 3 lầu, giá từ 5 tỷ", "sự kiện mỗi thứ bảy hằng tuần, đưa rước tận nơi", "5x10, 5x12, 5x14", "Vành đai 3 dài hơn 76 km". Số năm kinh nghiệm, số khách đã dẫn đi: **phải hỏi em Mạnh**, không tự đặt. Thiếu thì để `[__]`.

Caption bài đăng mang câu gây tò mò (kiểu "Cái gì mà … có, còn … thì không?"), còn 3 giây đầu trong video là uy tín. Soạn caption theo skill1 mục 8.

## 4. Quy tắc giọng văn
- Nói như đang tư vấn một người: "anh chị", "em", cuối câu "nha", "đó", "luôn". Câu ngắn, mỗi câu một ý.
- Con số trước, giải thích sau. Liệt kê đúng 3 thứ, mỗi thứ 2–4 chữ ("đi xa xem nhà", "sợ giá ảo").
- Đúng một chữ "Nhưng" để lật ở phần 4; chữ "Nhưng" ở phần 2 chỉ để mở vòng lặp.
- Soi vào người xem bằng câu điều kiện: "Nếu anh chị cũng đang…, và tò mò…, thì chắc chắn đừng bỏ qua…".
- Không tiếng Anh khi có từ Việt ("xem địa chỉ", không "check"; "bán tốt nhất", không "best seller").
- Cấm: "cam kết lợi nhuận", "chắc chắn tăng giá", giá hoặc chiết khấu chưa có chính sách chính thức.
- Tốc độ đọc khoảng 4,4 âm tiết/giây như em Mạnh (video mẫu 4,9 là hơi gấp với khách mua nhà).

## 5. Phong cách hình
**Quay:** một lần quay liên tục, trung cảnh ngang hông, máy cố định ngang mắt, mắt ở 30–35% chiều cao, phông là bảng tên dự án, sa bàn hoặc backdrop sự kiện. Micro cài áo. Đoạn cuối: chỉ tay xuống 2s rồi vẫy.

**Cắt:** cắt sát mọi chỗ ngừng trên 0,3s (auto-editor hoặc theo giây của từ). Mỗi chỗ cắt nhảy đổi khung xen kẽ 100% ↔ 107% (crop + scale, giữ mắt cùng độ cao) để giấu cắt. Đoạn hình dài tối đa khoảng 8s rồi đổi khung, kể cả khi không có chỗ cắt.

**Phụ đề 2 tầng** (thay phụ đề kiểu C trong loại video này, hỏi người dùng ở điểm dừng 1 lần đầu dùng):
- Dòng trên: chữ thường, trắng, Be Vietnam Pro SemiBold khoảng 42px, bóng tối mảnh, hiện **từng chữ theo lời**, ở y ≈ 920 (dưới cằm).
- Dòng dưới: **cụm từ khóa in hoa**, Montserrat Black khoảng 72px, vàng `#FFC93C` viền navy, mờ vào 0,15s cả cụm (không đổi màu từng chữ, để khác kênh @caomanhvinhomes), ở y ≈ 1000. Chỉ hiện khi câu có số, lợi ích, nỗi đau hoặc tên sự kiện.
- 3–6 chữ mỗi trang, trang mới thay trang cũ, không tách từ ghép.

**Thẻ thông tin:**
- Hình chữ nhật bo góc 14px, nền navy `#0E1E3D` đục 85%, viền vàng 2px, ô icon vàng bên trái (icon navy), chữ chính trắng hoặc vàng, dòng nhãn nhỏ bên dưới.
- Vùng đặt: y 1100–1380 (giữa ngực), giữa khung, chừa 1/4 dưới và mép phải cho nút TikTok. Không che mặt, miệng.
- Màu theo nghĩa: vàng = tích cực, đỏ `#E53935` = khó khăn ✕ ⚠, vàng ✓ = giải pháp.
- Thẻ vào trước chữ được nói 0,1–0,2s. Số đếm lên trong 0,5s rồi đứng. Danh sách bật từng dòng đúng lúc nói dòng đó. Thẻ ở lại tới khi ý đổi, ra bằng mờ 0,15s.
- Kiểu vào xoay vòng: bật (scale 0,9 → 1), trượt trái, trượt phải, trượt lên.
- Kết: nền mờ (gblur 20) + tối 35%, poster hoặc thẻ chính sách trượt lên ở y 500–1250, rồi khối liên hệ y 1100–1430.

**Âm thanh:** -14 LUFS, đỉnh ≤ -1 dB, giọng nén vừa. Tiếng pop nhỏ khoảng -27 dB mỗi khi thẻ bật (không quá 1 tiếng mỗi 1s), whoosh khi vào phần kêu gọi. Nhạc nền nếu có thì dưới giọng khoảng 18 dB.

## 6. Công cụ
- Máy người dùng: `E:\AI Video Editor` (dự án) và `E:\Tools` (FFmpeg, faster-whisper, PySceneDetect, librosa, auto-editor, font Be Vietnam Pro). Chạy qua phiên Remote Control, `python -I -X utf8`. Xong thì dừng Remote Control.
- `ffprobe`: kiểm tra 1080x1920, 30fps CFR, HDR (HLG iPhone thì tonemap như skill1).
- faster-whisper large-v3-turbo, `word_timestamps=True`, không `initial_prompt`, sửa bằng `brand/glossary.json` → `words.json`.
- auto-editor hoặc ffmpeg `silencedetect` để cắt sát; ffmpeg `trim`/`concat` + `crop,scale` cho đổi khung.
- Phụ đề: file `.ass` 2 style (Top, Key), `\fad` và `\t` cho mờ vào, đốt bằng ffmpeg `subtitles=`.
- Thẻ: trước tiên đọc docstring `brand/tools/broll_text.py` và `vlog_build.py` (có `group`, `counter`, `button`, `sticker`, `card`) xem dựng được thẻ có icon chưa. Nếu chưa: vẽ thẻ PNG trong suốt bằng Pillow, ghép bằng ffmpeg `overlay=enable='between(t,a,b)'` có fade alpha. **Hỏi trước khi thêm công cụ mới vào `brand/tools/`** hoặc tải bộ icon (đề xuất Lucide, giấy phép ISC, vào `brand/icons/`); tạm thời vẽ ký hiệu đơn giản (✓ ✕ ! ? ghim, lịch, quà).
- `ffmpeg -af ebur128` đo âm lượng; `loudnorm` đưa về -14 LUFS.

## 7. Các bước và điểm dừng
1. **Brief.** Chủ đề, sự kiện hoặc chính sách, ngày, địa điểm, con số uy tín của em Mạnh, tài liệu (poster, chính sách), lời kêu gọi. Chỉ hỏi phần thiếu.
2. **Kịch bản + bảng thẻ.** Viết lời theo khung mục 3 và giọng mục 4, kèm bảng: câu → cụm từ khóa dòng vàng → thẻ (loại, chữ, icon, màu) → nguồn số liệu. Lưu `assets/<ngày>_<tên>/script.md`.
   - ⏸ **ĐIỂM DỪNG 1:** gửi kịch bản và bảng thẻ. Chờ người dùng duyệt hoặc sửa. Không quay, không dựng trước khi được duyệt.
3. **Kiểm tra clip đã quay:** ffprobe, ảnh ghép 1 khung/giây, nhận dạng giọng ra `words.json`. Đối chiếu lời thật với kịch bản, ghi câu nào khác.
4. **Cắt và đổi khung** ra `exports/_work/<tên>/base.mp4`. Bảng cắt ghi vào spec.
5. **Xem trước tĩnh:** xuất 4–6 khung tại giây của hook, thẻ số, danh sách, thẻ ✓, kêu gọi (ffmpeg `-ss` từng giây, ghép `tile`) ra `exports/_work/<tên>/preview.jpg`. Tự kiểm theo mục 8 rồi sửa.
   - ⏸ **ĐIỂM DỪNG 2:** gửi `preview.jpg` + danh sách giây của từng thẻ. Chờ duyệt kiểu chữ, màu thẻ, vị trí trước khi dựng đầy đủ.
6. **Dựng đầy đủ**: thẻ, phụ đề, đổi khung, pop, nền mờ + poster, chuẩn hóa -14 LUFS. Ra `exports/<tên>_saigon-park.mp4` (tên mới, không ghi đè).
7. **Kiểm tra MP4 thật** theo mục 8.
   - ⏸ **ĐIỂM DỪNG 3:** giao link video + ảnh xem nhanh + danh sách chữ trên hình + nhắc bản quyền nhạc. Hỏi có cần caption đăng bài không. Sửa theo phản hồi thì xuất tên mới, giữ bản cũ.
8. **Caption đăng bài** (nếu người dùng muốn) theo skill1 mục 8, dòng đầu là câu gây tò mò. Không tự đăng.

## 8. Kiểm tra trước khi gửi ở mỗi điểm dừng
- [ ] Giây 0 đã có lời, phụ đề và thẻ; 2 con số trong 3s đầu.
- [ ] Cứ 1–2s có một thay đổi (chữ vàng, thẻ, dòng danh sách); không đoạn nào trên 3s đứng yên.
- [ ] Thẻ không che mặt, miệng; chữ quan trọng không ở 1/4 dưới khung và mép phải.
- [ ] Thẻ vào đúng chữ (lệch không quá 0,2s); hai thẻ liền nhau khác kiểu vào.
- [ ] Số đọc = số trên thẻ = số trong tài liệu (`_note`).
- [ ] Tên đúng: VINH PHÚ LAND, Vinhomes Saigon Park, Hóc Môn, 0799.099.729.
- [ ] Không chữ, logo, tên người, poster của video mẫu hay kênh khác.
- [ ] 1080x1920, 30fps, 35–50s; -14 LUFS, đỉnh ≤ -1 dB; không khoảng lặng trên 0,3s trừ lúc vẫy chào.
- [ ] Mặt và giọng em Mạnh không bị chỉnh.

## Lỗi thường gặp
| Triệu chứng | Cách xử lý |
|---|---|
| Chỗ cắt nhảy giật mặt | Đổi khung 100% ↔ 107% ở mỗi chỗ cắt, giữ mắt cùng độ cao |
| Thẻ đến trễ | Lấy giây từ `words.json` sau khi cắt, không lấy từ clip gốc; thẻ vào `word.s - 0.15` |
| Quá nhiều chữ, rối | Dòng vàng chỉ cho câu có số hoặc ý chính; tối đa 2 thẻ cùng lúc |
| Tiếng pop dày, khó chịu | Tối đa 1 tiếng mỗi 1s, -27 dB, bỏ pop cho dòng danh sách thứ 2–3 |
| Whisper sai tên, số | `glossary.json`; đối chiếu với kịch bản đã duyệt |
| `UnicodeEncodeError` trên Windows | `python -I -X utf8` |
