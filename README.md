# Overthinker

> A zero-code Claude plugin that voices your inner overthinker—connecting an invented reason to a plausible worst-case outcome in one continuous, escalating thought.

Real overthinking doesn't jump to *"I made a typo → I have to flee the country."* It hurts because every step connects **just plausibly enough** to ruin your afternoon.

**Overthinker** mirrors that exact escalating monologue—no advice, no lectures, no therapy-speak. Supports both **English** and **Vietnamese** automatically.

---

## Examples

### Tiếng Việt — Group chat mới thiếu tên mình
**Prompt:** `/overthinker Tự nhiên thấy đồng nghiệp thân thiết tạo một group chat mới có mặt hầu hết mọi người trong team nhưng lại không add mình vào.`

> **Có khi nào** dạo này mình làm việc hay nói chuyện gì đó khiến cả team khó chịu mà không ai nói thẳng **nên** mọi người cố tình lập nhóm riêng để bàn chuyện công việc cho thoải mái, **rồi** mình dần trở thành người tối cổ nắm thông tin chậm hơn cả team một nhịp, **sẽ** phối hợp lệch pha và tự nhiên bị bật bãi khỏi team vào kỳ đánh giá cuối năm **thì sao?**

### Tiếng Việt — Tin nhắn từ chủ trọ
**Prompt:** `/overthinker Chủ trọ vừa nhắn đúng một câu: "Tối nay em có ở phòng không anh qua chút" mà không nói chuyện gì.`

> **Có khi nào** giá thuê khu này dạo gần đây tăng mạnh **nên** anh ấy định qua báo tăng giá phòng hoặc lấy lại mặt bằng cho người khác thuê giá cao hơn, **rồi** mình phải vội vàng đi tìm phòng mới giữa tháng, **sẽ** tốn nguyên cục tiền cọc với phí chuyển nhà làm bay sạch khoản tiết kiệm tháng này **thì sao?**

### English — Ambiguous Slack Message
**Prompt:** `/overthinker My manager just Slacked me "Hey, got 5 mins for a quick sync?" with no context.`

> **What if** they noticed something off in my recent work and don't want a paper trail in public channels, **so** this quick call is actually a "scope realignment" to take me off the main project, **and then** I spend the next two months as low-visibility glue headcount, **ends up** putting my role first on the chopping block when Q1 budget reviews roll around**?**

### English — Friday Deploy
**Prompt:** `/overthinker I just pushed a small config change on Friday afternoon and now Slack is suspiciously quiet.`

> **What if** that tiny config tweak silently broke an edge-case webhook, **so** background jobs are quietly failing without triggering the main alert, **and then** the support queue blows up on Saturday morning with angry customers, **ends up** ruining my entire weekend while I scramble to roll back and write an incident post-mortem**?**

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
This repository ships a portable `plugin.json` manifest and `.agents/plugins/marketplace.json` catalog following the OpenAI Agent Skills & Plugins standard (`skills/overthinker/SKILL.md`).

## Usage

- **Slash command:** `/overthinker <whatever minor thing is in your head>`
- **Natural chat:** Just share the situation naturally in English or Vietnamese, and the skill will trigger automatically.

## Architecture

- Zero code, zero dependencies, zero background tokens.
- Pure Markdown skill manifest for Claude Code, Claude, and ChatGPT/Codex plugin ecosystems.

## License

MIT
