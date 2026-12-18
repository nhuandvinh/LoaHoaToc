# Loa Hoả Tốc (Android)

App Android đọc to mã đơn **hoả tốc** (SPX Instant, Ahamove, BeDelivery, Grab, Green SM…) ngay khi
BigSeller chuyển đơn sang "Đang giao hàng", tức là shipper đã lấy hàng.

- Đăng nhập BigSeller ngay trong app (app không lưu mật khẩu, chỉ giữ phiên đăng nhập như trình duyệt).
- Chạy nền: cứ 30 giây quét BigSeller một lần, và cứ 5 giây hỏi lại riêng các đơn hoả tốc đang chờ shipper (bản 1.2), nên đơn vừa được lấy là đọc loa sau vài giây; chỉ **đọc** dữ liệu, không sửa đơn.
- Đọc bằng giọng tiếng Việt của điện thoại (nếu có) hoặc giọng có sẵn trong app. Từ bản 1.3: chữ cái đọc kiểu tiếng Anh (ây, bi, xi…), chữ số đọc tiếng Việt.
- Từ bản 1.4: loa kêu theo **âm lượng thông báo** của máy (đổi được sang Nhạc hoặc Báo thức trong Cài đặt) và được tăng âm cho to nhất (lọc trầm, nhấn dải giọng, nén, chặn đỉnh).
- Từ bản 1.5: đọc mã chậm và rõ hơn — nghỉ lâu hơn giữa các ký tự, ngắt hẳn sau mỗi nhóm 3 ký tự; giọng của điện thoại đọc chậm hơn một chút.

**Tải APK:** mục *Releases* bên phải → bản mới nhất → `LoaHoaToc.apk`.

Mã nguồn nằm trong `LoaHoaToc-src.zip`; GitHub Actions (`.github/workflows/build-apk.yml`) tự build APK
mỗi khi file zip được cập nhật.
