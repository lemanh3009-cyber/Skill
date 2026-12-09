# Phân tích video mẫu: talking-head một người nói + thẻ thông tin bật theo lời

Ngày phân tích: 09/12/2026. Video mẫu: quảng bá một lớp chia sẻ kỹ năng cho người làm sales (kênh khác). Chỉ học cấu trúc và phong cách, không dùng lại hình, tên, logo hay nhạc của video.

**Cách phân tích:** ffprobe, ffmpeg (dò cắt cảnh `scene`, ảnh tĩnh 2 khung/giây, đo âm lượng `ebur128`, `silencedetect`), librosa (đỉnh âm cao tần). Lời thoại được **đọc lại từ phụ đề in sẵn trên hình**, vì máy chủ cloud không tải được mô hình Whisper (mạng chặn). Phụ đề có thể khác lời nói ở vài chữ. Claude không nghe được âm thanh, nên phần nhạc nền và SFX chỉ là suy luận từ số đo.

Ảnh xem nhanh: `storyboard_2-5s.jpg` (mỗi ô cách 2,5s).

## 1. Thông số
- 1080x1920, 30fps, 42,7s. Âm lượng tích hợp **-14,0 LUFS**, LRA 2,2 LU (giọng nén rất chặt).
- Không có khoảng lặng nào dưới -35 dB dài quá 0,3s cho tới giây 40,5: mọi chỗ ngừng đã bị cắt sát.
- Tốc độ nói khoảng **4,9 âm tiết/giây** (~185 chữ trong ~39,5s), nhanh hơn mức 4,4 của em Mạnh.

## 2. Lời thoại và cấu trúc (6 phần)
| Giây | Phần | Lời (đọc từ phụ đề) | Thẻ hiện trên hình |
|---|---|---|---|
| 0–3,5 | **Hook uy tín** | "Với hơn 12 năm kinh nghiệm trong ngành bất động sản và gần 10 năm theo đuổi vị trí best seller." | Thẻ đếm số 9 → **12 NĂM** "Kinh nghiệm bất động sản"; thẻ cúp "10 năm Best Seller" |
| 3,5–7,5 | Uy tín 2 | "Nhưng bây giờ, Duyên lại đang quản lý đội ngũ hơn 2.000 môi giới từ Bắc vào Nam." | Thẻ đếm 1.109+ → **2.000+** "Môi giới"; 2 ghim Bắc · Nam nối nét đứt |
| 7,5–21 | **Nỗi đau chung** | "Cũng giống như mọi người thôi, người ta nói là môi giới bất động sản là như 3 đầu 6 tay vậy đó. Vừa chăm khách, vừa chăm anh em sale trong đội ngũ. Rồi tự quay clip, tự chạy quảng cáo, tự làm báo cáo, làm tất cả mọi thứ luôn. Và không thể nào có thể làm hết được." | Thẻ 3 đầu + 6 bàn tay bật từng cái; 2 chip xếp chồng; danh sách 3 dòng bật lần lượt; thẻ đỏ ✕ "Không thể làm hết" |
| 21–24 | **Cú lật** | "Nhưng Duyên đều có thể làm hết bằng đôi tay này." | Thẻ cam ✓ "Làm hết được / bằng đôi tay này" |
| 24–28 | Soi vào người xem + tò mò | "Và nếu như mọi người cũng đang gặp khó khăn đó, và tò mò tại sao Duyên có thể làm được điều đó…" | Chip đỏ ⚠ "Khó khăn"; thẻ ❓ "Tại sao … làm được?" |
| 28–37,5 | **Lời mời** | "…thì chắc chắn không thể bỏ qua cơ hội gặp Duyên trực tiếp tại Master Class, buổi chia sẻ hoàn toàn miễn phí … tại thị trường Đà Nẵng. Kéo dài trong 3 ngày 20, 21 và 22.11." | Chip micro "Gặp trực tiếp"; thẻ tên sự kiện; chip quà "Hoàn toàn miễn phí"; ghim "Đà Nẵng"; chip lịch "3 NGÀY" + 3 ô ngày bật lần lượt |
| 37,5–42,7 | **CTA** | "Check địa chỉ ở dưới đây nha!" + vẫy tay | Người nói chỉ tay xuống; nền mờ + tối; poster lịch trình trượt lên; chip "Hoàn toàn miễn phí" + chip địa chỉ |

Ghi chú: câu tò mò "Cái gì mà thành phố đáng sống nhất có mà Sài Gòn không có?" nằm ở **caption bài đăng**, không nằm trong lời. Tức là hook chia hai: caption gây tò mò, 3 giây đầu xây uy tín.

## 3. Hook 3 giây đầu
- Giây 0,0: đã có lời, phụ đề trắng và thẻ số. Không có khung hình trống.
- 0,5s: dòng vàng in hoa "12 NĂM KINH NGHIỆM" bật lên; số trong thẻ đếm 9 → 12.
- 1,5s: dòng vàng thứ hai "BẤT ĐỘNG SẢN".
- 2,0s: thẻ thứ hai "10 năm Best Seller" thay thẻ đầu.
- 3,0s: "VỊ TRÍ BEST SELLER".
- **Khoảng 4–5 thay đổi trên hình trong 3 giây đầu**, nhưng chỉ một người, một khung, không B-roll. Hai con số uy tín trong 3 giây, rồi "Nhưng bây giờ…" mở vòng lặp.

## 4. Nhịp cắt
- Một lần quay liên tục, đứng trước phông thương hiệu, trung cảnh ngang hông. **Không có B-roll.**
- Cắt nhảy (jump cut) rõ ở 7,5s, 31,0s, 37,5s: mỗi lần đổi khung nhẹ (zoom vào khoảng 5–10%) để giấu chỗ cắt. Các thay đổi nhỏ khác ở 10,2s, 11,35s, 22,6s, 28,7s.
- Các đoạn hình: 7,5s · 23,5s · 6,5s · 5,2s. Nhịp không đến từ cắt cảnh mà từ **chữ và thẻ: cứ 1–2s có một thứ mới bật lên**.
- Cuối video chuyển sang bố cục khác hẳn (nền mờ + poster) để báo hiệu phần kêu gọi.

## 5. Phụ đề (2 tầng)
- **Dòng trên:** chữ thường, trắng, cỡ nhỏ (khoảng 40px trên khung 1080), sans-serif đậm vừa, bóng tối mảnh. Hiện **từng chữ theo lời** (karaoke tích lũy), đặt ở **~48% chiều cao** (ngang cổ áo, dưới cằm).
- **Dòng dưới:** **cụm từ khóa in hoa**, đậm, cỡ lớn (khoảng 70px), màu vàng-cam gradient, viền hoặc ánh sáng tối. Xuất hiện từng chữ, mờ dần vào (blur/fade-in), ở **~52% chiều cao**. Chỉ hiện khi câu có từ khóa (số, lợi ích, nỗi đau, tên sự kiện).
- Một câu dài được chia nhiều trang 3–6 chữ, trang mới xóa trang cũ.

## 6. Thẻ thông tin (đồ họa chính)
- Hình chữ nhật bo góc ~12px, nền nâu-đen trong mờ, viền mảnh vàng, ô icon cam vuông bo góc bên trái, chữ trắng hoặc vàng; có dòng nhãn nhỏ bên dưới.
- Đặt ở **~60–72% chiều cao**, giữa khung, phủ lên ngực và tay người nói. **Không bao giờ che mặt.**
- Vào: bật nhẹ (scale 0,9 → 1 + fade 0,2s), số đếm lên, danh sách bật lần lượt theo đúng chữ đang nói. Ra: mờ dần.
- Màu theo nghĩa: cam/vàng = tích cực, **đỏ = khó khăn, ✕**, cam ✓ = giải pháp.
- Loại thẻ đã dùng: thẻ số đếm, thẻ có icon, chip 1 dòng, danh sách xếp chồng 2–3 dòng, ghim địa điểm nối nét đứt, ô ngày, thẻ câu hỏi.

## 7. Âm thanh (suy luận, chưa nghe)
- Đỉnh âm cao tần xuất hiện cứ 1–1,5s và trùng khá sát lúc thẻ bật (12,55 · 16,25 · 17,5 · 18,45 · 19,7 · 22,65 · 37,6s): **có thể** có tiếng pop/whoosh nhỏ mỗi lần thẻ vào.
- Sau khi hết lời (40,5s), mức âm còn khoảng -39 dB: có thể là nhạc nền rất nhỏ hoặc tiếng phòng. Cần người dùng nghe xác nhận.

## 8. Điểm nên học và điểm không theo
**Học:** hook uy tín bằng 2 con số trong 3s; cấu trúc uy tín → nỗi đau chung → cú lật → soi vào người xem → lời mời → CTA chỉ tay xuống; thẻ thông tin bật đúng chữ; 2 tầng phụ đề; jump cut có đổi khung; CTA bằng poster trên nền mờ.
**Không theo:** tốc độ nói 4,9 âm tiết/giây hơi gấp với khách mua nhà; chip địa chỉ và poster nằm ở 1/4 dưới khung (bị caption TikTok che); chữ tiếng Anh ("Best Seller", "Check").
