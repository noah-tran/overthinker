# Overthinker

> A zero-code Claude & ChatGPT/Codex plugin that voices your inner overthinker—connecting an invented reason to a plausible worst-case outcome in a natural, escalating inner monologue.

Real overthinking doesn't jump to *"I made a typo → I have to flee the country."* It hurts because every step connects **just plausibly enough** to ruin your afternoon.

**Overthinker** mirrors that exact escalating monologue—varied in rhythm and length so it sounds like a real brain spiralling, with no advice, no lectures, and no therapy-speak. Supports both **English** and **Vietnamese** automatically.

---

## Examples

### Tiếng Việt — Group chat mới thiếu tên mình
**Prompt:** `/overthink Tự nhiên thấy đồng nghiệp thân thiết tạo một group chat mới có mặt hầu hết mọi người trong team nhưng lại không add mình vào.`

> Có khi nào dạo này mình làm việc hay nói chuyện gì đó khiến cả team khó chịu mà không ai nói thẳng nên mọi người cố tình lập nhóm riêng để bàn chuyện công việc cho thoải mái không? Rồi từ từ chuyện quan trọng gì cũng chốt trong đó trước, mình thành người tối cổ nắm thông tin chậm hơn cả team một nhịp, phối hợp lệch pha miết xong tự nhiên bị bật bãi khỏi team vào kỳ đánh giá cuối năm thì sao?

### Tiếng Việt — Tin nhắn từ chủ trọ
**Prompt:** `/overthink Chủ trọ vừa nhắn đúng một câu: "Tối nay em có ở phòng không anh qua chút" mà không nói chuyện gì.`

> Hay là giá thuê khu này dạo gần đây tăng mạnh nên anh ấy định qua báo tăng tiền phòng, không thì lấy lại mặt bằng cho người khác thuê giá cao hơn? Nghĩ cảnh giữa tháng phải lật đật đi tìm phòng mới, bay nguyên cục tiền cọc với phí chuyển nhà sạch luôn khoản tiết kiệm tháng này là thấy oải rồi.

### English — Ambiguous Slack Message
**Prompt:** `/overthink My manager just Slacked me "Hey, got 5 mins for a quick sync?" with no context.`

> Wait, what if they noticed something off in my recent work and don't want a paper trail in public channels, so this "quick sync" is actually a quiet scope realignment to pull me off the main project? Then I spend the next two months stuck doing low-visibility glue work, and by the time Q1 budget reviews roll around my role is the easiest one to put on the chopping block.

### English — Friday Deploy
**Prompt:** `/overthink I just pushed a small config change on Friday afternoon and now Slack is suspiciously quiet.`

> What if that tiny config tweak silently broke an edge-case webhook, so background jobs are quietly failing without triggering the main alert, and then the support queue blows up on Saturday morning and ruins my entire weekend while I scramble to roll back and write an incident post-mortem?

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

- **Slash command:** `/overthink <whatever minor thing is in your head>`
- **Natural chat:** Just share the situation naturally in English or Vietnamese, and the skill will trigger automatically.

## Architecture

- Zero code, zero dependencies, zero background tokens.
- Pure Markdown skill manifest for Claude Code, Claude, and ChatGPT/Codex plugin ecosystems.

## License

MIT
