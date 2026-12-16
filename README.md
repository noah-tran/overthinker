# Overthinker

> A zero-code Claude & ChatGPT/Codex plugin that voices your inner overthinker—from razor-sharp intrusive one-liners to full breathless domino spirals, with zero advice and zero therapy-speak.

Real overthinking doesn't jump to *"I made a typo → I have to flee the country."* It hurts because every step connects **just plausibly enough** to ruin your afternoon.

**Overthinker** adapts dynamically to what you feed it:
- **Vague or minimal prompt?** It uncovers an **unexpected blind spot**—100% realistic and grounded in your actual daily life/memory context, never impossible or cartoon-absurd.
- **Detailed, context-rich prompt?** It locks onto the **exact nerve** of your situation and **magnifies** the most realistic dominoes to a deadpan peak.
- **Unscripted length & rhythm:** Anything from a dry 1-line realization to a full snowballing paragraph—automatically mirroring **English** or **Vietnamese**.

---

## Examples

### Tiếng Việt — Prompt ngắn/chung chung (Unexpected blind-spot nhưng 100% có thật)
**Prompt:** `/overthink Sáng nay đi làm không kẹt xe miếng nào luôn.`

> Khoan... đường thoáng bất thường giờ này khéo là tối qua trên group công ty có tin nhắn báo hôm nay cả tòa nhà cắt điện bảo trì chuyển sang WFH mà mình tắt thông báo đi ngủ sớm chưa đọc, lát chạy tới nơi đứng chơ vơ trước cửa khóa rồi lại lủi thủi ôm laptop quay xe về cho coi.

### Tiếng Việt — Prompt đủ ngữ cảnh (Sát thực tế & phóng đại dài hơi)
**Prompt:** `/overthink Tự nhiên thấy đồng nghiệp thân thiết tạo một group chat mới có mặt hầu hết mọi người trong team nhưng lại không add mình vào.`

> Tự nhiên thấy lạnh sống lưng nha. Có khi nào dạo này mình làm việc hay lỡ miệng câu nào khiến cả đám khó chịu mà không ai nói thẳng, nên mọi người âm thầm lập ổ riêng để bàn việc cho đỡ vướng mình không? Xong từ từ mấy chuyện quan trọng, đổi deadline hay chia task ngon gì cũng chốt hết trong đó trước, mình ngồi ngay cạnh mà thành người tối cổ nắm thông tin chậm hơn cả team một nhịp. Cứ phối hợp lệch pha lặt vặt vậy vài tháng rồi tới kỳ review cuối năm sếp nhìn vào lại tưởng mình hết nhiệt huyết, cho tên mình lên đầu danh sách cắt giảm nhân sự lúc nào không hay luôn.

### English — Minimal / Vague Prompt (Unexpected Sideways Leap)
**Prompt:** `/overthink Today has been suspiciously peaceful.`

> That usually means an autopay silently bounced three weeks ago, the warning emails went straight to Promotions, and at 4:58 PM on Friday some utility or subscription I forgot existed is going to lock my account right before a long weekend.

### English — Context-Rich Prompt (Spot-On Magnified Spiral)
**Prompt:** `/overthink My manager just Slacked me "Hey, got 5 mins for a quick sync?" at 4:30 PM with no context.`

> Nobody sends a contextless "quick sync" at 4:30 PM for good news. They definitely spotted something off in my recent deliverables and don't want a written paper trail in public channels, so this five-minute call is actually a polite "scope realignment" to pull me off the flagship project. Next thing I know, I'm spending the next two quarters doing invisible maintenance tickets while someone else demos the work I started, and when Q1 budget cuts roll around my seat is the easiest line item on the spreadsheet to erase.

---

## Installation

### Claude Code Marketplace
```bash
/plugin marketplace add noah-tran/overthinker
/plugin install overthinker@overthinker-marketplace
```

### Claude Code (Local Plugin)
```bash
git clone https://github.com/noah-tran/overthinker.git
claude --plugin-dir ./overthinker
```

### ChatGPT / OpenAI Codex
This repository ships a portable `plugin.json` manifest and `.agents/plugins/marketplace.json` catalog following the OpenAI Agent Skills & Plugins standard (`skills/overthink/SKILL.md`).

## Usage

- **Slash command:** `/overthink <anything—from a 3-word mood to a full story>`
- **Natural chat:** Share a worry or ambiguous moment naturally in English or Vietnamese, and the skill triggers automatically.

## Architecture

- Zero code, zero dependencies, zero background tokens.
- Pure Markdown skill manifest for Claude Code, Claude, and ChatGPT/Codex plugin ecosystems.

## License

MIT
