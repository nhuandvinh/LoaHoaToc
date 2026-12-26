# Loa Hoả Tốc (Android)

App Android đọc to mã đơn **hoả tốc** (SPX Instant, Ahamove, BeDelivery, Grab, Green SM…) ngay khi
BigSeller chuyển đơn sang "Đang giao hàng", tức là shipper đã lấy hàng.

- Đăng nhập BigSeller ngay trong app (app không lưu mật khẩu, chỉ giữ phiên đăng nhập như trình duyệt).
- Chạy nền: cứ 30 giây quét BigSeller một lần, và cứ 2 giây (trước bản 2.1: 5 giây) hỏi lại riêng các đơn hoả tốc đang chờ shipper, nên đơn vừa được lấy là đọc loa sau vài giây; chỉ **đọc** dữ liệu, không sửa đơn.
- Đọc bằng giọng tiếng Việt của điện thoại (nếu có) hoặc giọng có sẵn trong app. Từ bản 2.0: giọng có sẵn là Mỹ Duyên (nữ miền Nam, làm bằng VieNeu-TTS, giấy phép Apache-2.0); câu đọc "Đơn hoả tốc …, đã lấy hàng."; chữ cái (từ 2.0.2): A A, B Bê, C Xê, D Đê, E E, F Ép, G Gờ, H Hắt, I I, J Giê, K Ca, L Lờ, M Mờ, N Nờ, O Ô, P Pi, Q Quy, R Rờ, S Ét, T Tê, U U, V Vê, W Đắp du, X Éx, Y i dài, Z Zét; chữ số đọc tiếng Việt.
- Từ bản 1.7: danh sách đơn đang chờ có nút lọc theo đơn vị vận chuyển (Tất cả hoặc 1 hãng, kèm số đơn) và ô tìm mã đơn.
- Từ bản 1.7.2: tên hãng theo hãng mà sàn đang ghi cho đơn (TikTok có lúc đổi hãng giữa chừng, "Đơn vị vận chuyển" của BigSeller vẫn giữ hãng ban đầu). Nút lọc gom theo tên hãng đó.
- Từ bản 1.8: đơn hoả tốc TikTok đang Chờ lấy hàng được nhờ BigSeller đồng bộ lại 20 giây/lần (như nút "Đồng bộ đơn hàng"), để loa báo sớm hơn. Tắt được trong Cài đặt.
- Từ bản 2.0.1: chữ D đọc "Đê", T đọc "Tê", U đọc "U", J ("Giây") đọc rõ âm "gi" hơn; các ký tự trong mã đọc cách đều nhau (bỏ ngắt sau mỗi 3 ký tự — mã 4 ký tự như 1D50 không còn bị tách "1D5 … 0").
- Từ bản 2.0.2: chữ cái đọc theo bảng mới: A "A", B "Bê", C "Xê", L "Lờ", M "Mờ", N "Nờ", R "Rờ", V "Vê" (các chữ khác giữ như 2.0.1).
- Từ bản 2.0.3: chữ J đọc "Giê" như chữ J tiếng Anh (âm đầu bật rõ; giọng Nam đọc "giây" nghe thành "dây").
- Từ bản 2.0.4 (sau khi BigSeller cập nhật web 23/12, các lệnh vẫn như cũ): đơn hoả tốc TikTok Chờ lấy hàng được đồng bộ 10 giây/lần; BigSeller cập nhật trạng thái 1–4 giây sau đồng bộ nên app hỏi lại ~3 giây sau mỗi lần đồng bộ; TikTok từ chối 1 đơn (đồng bộ dày quá) thì chỉ chờ riêng đơn đó 20 giây rồi thử lại, không còn nghỉ cả 5 phút; chỉ nghỉ 5 phút khi lỗi mạng 3 lượt liền.
- Từ bản 2.1: hỏi lại các đơn đang chờ 2 giây/lần bằng 1 lệnh cho tất cả (trước: 5 giây, mỗi hãng 1 lệnh rồi tra thêm từng đơn); đồng bộ đơn TikTok đang chờ 5 giây/lần (trước 10) và đơn Shopee 20 giây/lần (để bù những đơn Shopee báo sót về BigSeller, có đơn trễ 2–6 phút); BigSeller từ chối vì 2 nơi đồng bộ cùng 1 đơn cùng lúc thì thử lại sau 2 giây thay vì 20–60 giây.
- Từ bản 1.4: loa kêu theo **âm lượng thông báo** của máy (đổi được sang Nhạc hoặc Báo thức trong Cài đặt) và được tăng âm cho to nhất (lọc trầm, nhấn dải giọng, nén, chặn đỉnh).

**Tải APK:** mục *Releases* bên phải → bản mới nhất → `LoaHoaToc.apk`.

Mã nguồn nằm trong `LoaHoaToc-src.zip`; GitHub Actions (`.github/workflows/build-apk.yml`) tự build APK
mỗi khi file zip được cập nhật.
