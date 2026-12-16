# Overthinker

> A zero-code Claude & ChatGPT/Codex plugin that voices an inner overthinker in a concise, bone-dry deadpan monologue—deducing what happens next straight from human nature and your prompt's context, with zero personal-memory bleed and zero therapy-speak.

Real overthinking doesn't scream or invent movie subplots. It states an uncomfortably plausible chain of human behavior in three flat sentences and leaves you staring at the last line.

**Overthinker** calibrates naturally to every prompt:
- **Concise & unmistakably deadpan:** Tight 2–4 sentence monologues delivered completely straight-faced—no emotional fluff, no exclamation marks, ending on one quiet, devastatingly specific detail.
- **Causal deduction, never random drama:** Every beat grows organically out of the prompt's own mechanics—whether spiralling **negatively** or **positively ("delulu" future-planning)**.
- **100% neutral context:** Matches your prompt's POV (yours or someone else's) while injecting **zero** saved AI memory or profile trivia.
- **Bilingual:** Mirrors **English** or **Vietnamese** automatically.

---

## Examples

### Tiếng Việt — Độc thoại deadpan gọn, suy từ tâm lý tập thể
**Prompt:** `/overthink Tôi tạo một hub để collect idea của mọi người trong team để phát triển app.`

> Gửi link vô channel xong cả đám thả 👍 với 🔥 kín bên dưới, rồi không một ai bấm vào điền. Hai tuần sau mở ra có đúng ba dòng: hai cái mình tự ghi mồi từ hôm đầu, một cái của đứa ngồi cạnh viết đại cho đỡ trống. Quý sau đúng cái ý mình ghi đầu tiên lại lên roadmap qua một cuộc họp khác dưới tên người khác, còn link cái hub vẫn ghim trên đầu channel, mỗi tháng có đúng một view là của mình bấm vô kiểm tra.

### Tiếng Việt — Deadpan tích cực / "Delulu"
**Prompt:** `/overthink Mới đăng thử cái side project làm chơi cuối tuần lên mạng mà tự nhiên có 3 người lạ vào hỏi mua bản Pro luôn.`

> Chưa kịp gắn trang thanh toán mà đã có ba người lạ tự nhắn hỏi chỗ xuống tiền thì tuần sau mở cổng thu phí kiểu gì đơn cũng nhảy đều mỗi sáng. Ba tháng nữa doanh thu vượt lương cứng là phải thuê kế toán mở pháp nhân riêng, nên tối nay chắc ngồi nháp sẵn thư xin nghỉ việc sao cho câu chữ vừa khiêm tốn vừa không làm anh em ở lại chạnh lòng.

### English — Third-Party Observation (Bone-Dry Workplace Read)
**Prompt:** `/overthink A coworker who never dresses up suddenly came into the office on a Tuesday wearing a full blazer and took a 45-minute "dentist appointment" at 11 AM.`

> Nobody wears a structured blazer for an 11 AM cavity filling. That is a final-round panel interview three blocks away, which means a fifteen-minute "Quick Catch-Up" is landing on their manager's calendar next Friday, and within three weeks the rest of the team will be splitting their Q3 tickets for zero extra pay.

### English — Deadpan Positive Escalation
**Prompt:** `/overthink The VP casually reacted with a fire emoji on my slide deck in the public channel.`

> Every director in that channel just quietly updated where my name sits on the org chart. Tonight that deck gets forwarded into the board prep folder, next month I get pulled into leading a cross-org initiative two levels above my pay grade, and by Q4 I'll be canceling weekend plans to maintain a reputation I accidentally built off one slide.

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

- **Slash command:** `/overthink <any situation—yours, a coworker's, or a passing thought>`
- **Natural chat:** Share a situation, tiny win, or ambiguous moment naturally in English or Vietnamese, and the skill triggers automatically.

## Architecture

- Zero code, zero dependencies, zero background tokens.
- Pure Markdown skill manifest for Claude Code, Claude, and ChatGPT/Codex plugin ecosystems.

## License

MIT
