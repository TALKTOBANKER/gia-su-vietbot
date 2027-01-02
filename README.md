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

## Kỹ thuật
- `index.html` — app (trang chủ chọn môn + khung hỏi bài Toto + cài đặt), Tailwind CDN, `localStorage` lưu lớp/môn.
- `vietbot-config.js` — cấu hình chatbot VietBot (API key/token vẫn theo cơ chế hiện có của VietBot; app không thêm key mới).
- `server.js` + `package.json` — server tĩnh (Express) khi deploy Node.
- `logo.png` — logo gốc.

## MCP slide/game
- MCP slide/game nằm ở repo riêng (Public): https://github.com/TALKTOBANKER/gia-su-slide-game-mcp
- Hướng dẫn gắn MCP vào Vietbot: xem `MCP-SLIDE-GAME.md` trong repo này.
- Tools: `tao_slide_hoc_tap` (sinh slide bài học), `tao_mini_game_hoc_tap` (sinh mini game học tập), `huong_dan_slide_game` (hướng dẫn dùng slide/game).
- Endpoint MCP: `POST /mcp` (JSON-RPC 2.0) trên Cloudflare Worker; kiểm tra sống: `GET /health`.
- Token MCP (nếu bật) đặt ở secret phía Worker/Vietbot, không ghi trong repo và không hiện trên giao diện app gia sư.
