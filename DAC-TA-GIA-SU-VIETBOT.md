# ĐẶC TẢ GIA SƯ VIETBOT — chốt tách riêng 01/01/2027

App riêng, mục nào ra mục đó. Chỉ vai trò môn học + hỏi bài thầy Toto (VietBot).

## 1. Trang chủ
- Mở app vào thẳng trang chủ. Logo `logo.png`. Không hologram, không ba chấm/menu mở rộng, không đăng nhập/thông báo.
- Chọn lớp + môn/vai trò ở trang chủ ngoài khung chat; vào hỏi bài không chọn lại. Môn: Toán, Tiếng Việt/Văn, Tiếng Anh, Khoa học tự nhiên, Lịch sử/Địa lý.
- Nút chính duy nhất: Hỏi bài thầy Toto. Chữ trọn không cắt/tràn ngang, nút to chạm điện thoại dọc/ngang, vùng an toàn thanh hệ thống.

## 2. Hỏi bài thầy Toto
- Gõ chữ, chụp/chọn ảnh bài tập trong khung hỏi bài. Chỉ JPEG/PNG tối đa 1 MiB phía VietBot: app tự nén dưới 1 MiB, sửa EXIF, giữ chữ rõ; không file/PDF/video, báo giới hạn tiếng Việt rõ ràng, không crash.
- Chỉ báo đã gửi khi VietBot xác nhận thật. Lỗi mạng/server hiện thông báo tiếng Việt trong app, tuyệt đối không văng.
- Thầy xưng thầy, giảng từng bước, hỏi gợi mở, kiểm tra bé hiểu, tuyệt đối không bài/câu/số mẫu, không làm hộ nguyên bài. Công thức hiện đẹp, không mã thô.
- Gọi thoại thầy Toto khi VietBot product hỗ trợ: phụ đề Việt hai chiều, rớt tự nối lại giữ ngữ cảnh, không văng.

## 3. Cấm lẫn
- Không Titi, không Gemini, không API key Gemini, không titi-proxy, không khung chat Gemini.
- Không Mini Game, không Quản lý giờ học/PIN/mã gia đình trong app này.
- Không ghi chú MCP/token/kỹ thuật trên giao diện.

## 4. VietBot chưa nối
- Chờ link product chính thức + token nhúng Cách 2 đúng Agent Thầy Toto/thiết bị/domain product. Chưa có thì hiện "Đang kết nối VietBot", nói rõ chưa nối, không trả lời giả.
- Không token/key/mật khẩu trong repo/app/log. Người dùng không đăng nhập VietBot.

## 5. Cài đặt / Hướng dẫn / Gói phí
- Cài đặt chỉ vai trò lớp/môn đã lưu + gói phí. Khoan khóa giá, bản test mở hết, không hộp thanh toán giả/mở khóa giả.
- Hướng dẫn đơn giản cho người mới: chọn lớp/môn → hỏi thầy → chụp bài → nghe thầy giảng. Không ghi tên giọng/ghi chú kỹ thuật. Giọng hướng dẫn cũ của app gộp không dùng lại vì còn nhắc Titi/Mini game; thu lại khi chị chốt.

## 6. Đóng gói
- Aistudio chỉ bọc WebView/native quanh đặc tả này, khóa cứng màu UI/logo/bố cục, ép sáng, cấm tự đổi theme/logic.
- targetSdk API 35+ ưu tiên 36, minSdk 24, Billing 8.x khi khóa gói, R8 keep cầu nối, debug symbols FULL + mapping.
- Test release máy thật: mở app, chọn lớp/môn, hỏi chữ, gửi ảnh lớn tự nén, gọi thoại, lỗi mạng không văng, Back, chế độ tối vẫn sáng. Chưa nối VietBot product thì báo thẳng chưa test được hỏi bài thật.
- Không Publish, chị tự xuất bản.
