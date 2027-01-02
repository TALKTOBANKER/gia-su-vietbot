# Gan MCP Slide + Mini Game vao Gia Su VietBot

Repo MCP: https://github.com/TALKTOBANKER/gia-su-slide-game-mcp
Cong cu: `tao_slide_hoc_tap`, `tao_mini_game_hoc_tap`, `huong_dan_slide_game`.

## Trien khai (Cloudflare Worker mien phi)
```bash
npx wrangler deploy
npx wrangler secret put MCP_TOKEN
```

## Cau hinh mau VietBot
VietBot Manager -> Agent thay Toto -> MCP/Cong cu -> them MCP HTTP:
- Ten: `gia-su-slide-game-mcp`
- URL: `https://gia-su-slide-game-mcp.<tai-khoan>.workers.dev/mcp?token=<MCP_TOKEN>`
- SSE cu (neu can): `https://gia-su-slide-game-mcp.<tai-khoan>.workers.dev/sse?token=<MCP_TOKEN>`

Kiem tra: hoi bot "Tao slide phan so lop 4" -> bot goi `tao_slide_hoc_tap`;
"Tao mini game 3 cau toan lop 4" -> bot goi `tao_mini_game_hoc_tap`.
Quy tac: be du doan truoc, sai chi goi y, tuyet doi khong lam bai mau.
