# Loa Hoả Tốc (Android)

App Android đọc to mã đơn **hoả tốc** (SPX Instant, Ahamove, BeDelivery, Grab, Green SM…) ngay khi
BigSeller chuyển đơn sang "Đang giao hàng", tức là shipper đã lấy hàng.

- Đăng nhập BigSeller ngay trong app (app không lưu mật khẩu, chỉ giữ phiên đăng nhập như trình duyệt).
- Chạy nền, cứ 30 giây hỏi BigSeller một lần; chỉ **đọc** dữ liệu, không sửa đơn.
- Đọc bằng giọng tiếng Việt của điện thoại (nếu có) hoặc giọng có sẵn trong app.

**Tải APK:** mục *Releases* bên phải → bản mới nhất → `LoaHoaToc.apk`.

Mã nguồn nằm trong `LoaHoaToc-src.zip`; GitHub Actions (`.github/workflows/build-apk.yml`) tự build APK
mỗi khi file zip được cập nhật.
