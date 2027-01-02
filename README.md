# Gia Sư VietBot — repo riêng

App riêng tách từ Gia Sư AI Mini Cho Bé theo chốt chị 01/01/2027: **chỉ vai trò môn học + hỏi bài thầy Toto (VietBot)**.

## Phạm vi duy nhất
- Trang chủ: chọn lớp + môn học/vai trò (Toán, Tiếng Việt/Văn, Tiếng Anh, Khoa học tự nhiên, Lịch sử/Địa lý), vào hỏi bài thầy Toto.
- Khung hỏi bài Toto: gõ chữ, chụp/chọn ảnh bài tập (JPEG/PNG, app tự nén dưới 1 MiB, sửa EXIF), gọi thoại thầy Toto nếu VietBot hỗ trợ, phụ đề tiếng Việt.
- Thầy giảng từng bước, gợi mở, tuyệt đối không bài/câu/số mẫu, không làm hộ nguyên bài.
- Cài đặt chỉ: vai trò lớp/môn đã lưu + gói phí (khoan khóa, bản test mở hết). Hướng dẫn sử dụng đơn giản cho phụ huynh/bé.
- Không đăng nhập, không nút thông báo. Logo: `logo.png` nguyên bản.

## Đã bỏ khỏi app này
- Cô Titi / Gemini / API key Gemini / titi-proxy — không còn trong app, không khung chat Gemini.
- Mini Game — app riêng sau này.
- Quản lý giờ học / PIN phụ huynh / mã gia đình — app riêng sau này.
- MCP/token/kỹ thuật không hiện trên giao diện.

## VietBot — trạng thái nối
- Thầy Toto = agent VietBot riêng (role thầy giáo xưng thầy, giọng Nam vi-VN).
- **Chưa nối thật:** VietBot đã tách staging/product, chờ link product chính thức của chị. Chưa có token nhúng Cách 2 cho môi trường product/domain app. App hiện **"Đang kết nối VietBot"**, nói rõ chưa nối, cấm giả lập trả lời, cấm dùng Gemini thay VietBot.
- Khi chị gửi link product: sinh token nhúng đúng Agent Thầy Toto + thiết bị đại diện + domain/môi trường product, gắn phía đóng gói an toàn, test visitor không đăng nhập hỏi chữ/gửi ảnh/gọi thoại mới tính nối xong.
- Repo này **không chứa token/key/mật khẩu/dữ liệu riêng**. Không ghi giá trị token vào repo/chat/log.

## Đóng gói
Aistudio chỉ bọc, không can thiệp: xem `PROMPT-AISTUDIO-DONG-GOI.txt`. Đặc tả khóa: `DAC-TA-GIA-SU-VIETBOT.md`. Khoan khóa giá, không Publish, chị tự xuất bản sau test máy thật. Repo Public khi chị chốt đưa Aistudio; app xuất bản xong chuyển Private ngay.

## MCP slide/game
- MCP slide/game nằm ở repo riêng: https://github.com/TALKTOBANKER/gia-su-slide-game-mcp (Public).
- Hướng dẫn gắn MCP vào Vietbot: xem `MCP-SLIDE-GAME.md` trong repo này.
- Tools: `slide_deck` (bộ slide JSON: title, subtitle, bullets, note, emoji, layout), `game_quiz` (trắc nghiệm 2-4 đáp án + giải thích), `game_match`, `game_order`, `game_memory`.
- MCP chạy trên Cloudflare Worker (Streamable HTTP, JSON-RPC), không chứa token/key; chỉ trả JSON slide/game cho agent, không tự sinh nội dung.
- MCP/token/kỹ thuật không hiện trên giao diện app gia sư.
