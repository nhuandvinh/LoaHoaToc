# Loa Hoả Tốc (Android)

App Android đọc to mã đơn **hoả tốc** (SPX Instant, Ahamove, BeDelivery, Grab, Green SM…) ngay khi
BigSeller chuyển đơn sang "Đang giao hàng", tức là shipper đã lấy hàng.

- Đăng nhập BigSeller ngay trong app (app không lưu mật khẩu, chỉ giữ phiên đăng nhập như trình duyệt).
- Chạy nền: cứ 30 giây quét BigSeller một lần, và cứ 5 giây hỏi lại riêng các đơn hoả tốc đang chờ shipper (bản 1.2), nên đơn vừa được lấy là đọc loa sau vài giây; chỉ **đọc** dữ liệu, không sửa đơn.
- Đọc bằng giọng tiếng Việt của điện thoại (nếu có) hoặc giọng có sẵn trong app. Chữ cái đọc theo cách shop đọc (từ bản 1.7): a, bê, xê, đê, e, ép, gờ, hắt, i, giây, ca, lờ, mờ, nờ, o, pi, quy, rờ, sờ, tê, u, vê, vê kép, ích xì, y dài, zét; chữ số đọc tiếng Việt.
- Từ bản 1.7: danh sách đơn đang chờ có nút lọc theo đơn vị vận chuyển (Tất cả hoặc 1 hãng, kèm số đơn) và ô tìm mã đơn.
- Từ bản 1.7.1: tên hãng lấy theo "Đơn vị vận chuyển" của BigSeller. Nếu sàn ghi hãng khác (vd BigSeller xếp BeDelivery nhưng TikTok ghi Ahamove) thì hiện thêm dòng nhỏ "TikTok ghi hãng Ahamove".
- Từ bản 1.4: loa kêu theo **âm lượng thông báo** của máy (đổi được sang Nhạc hoặc Báo thức trong Cài đặt) và được tăng âm cho to nhất (lọc trầm, nhấn dải giọng, nén, chặn đỉnh).

**Tải APK:** mục *Releases* bên phải → bản mới nhất → `LoaHoaToc.apk`.

Mã nguồn nằm trong `LoaHoaToc-src.zip`; GitHub Actions (`.github/workflows/build-apk.yml`) tự build APK
mỗi khi file zip được cập nhật.
