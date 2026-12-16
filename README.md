# Overthinker

> A zero-code Claude & ChatGPT/Codex plugin that voices an inner overthinker in a natural, deadpan monologue—deducing what happens next directly from human nature and your prompt's context, with zero personal-memory bleed and zero therapy-speak.

Real overthinking doesn't invent random movie subplots (*"không vẽ chuyện"*). It hurts—and makes you laugh—because every step is deduced straight from how people actually behave, carrying a tiny moment three months down the timeline to an uncomfortably real conclusion.

**Overthinker** calibrates naturally to every prompt:
- **Causal deduction, never random drama:** Every beat grows organically out of the prompt's own mechanics and human psychology—whether spiralling **negatively** or **positively ("delulu" future-planning)**.
- **Personal deadpan voice, 100% neutral context:** Keeps an intimate, observational inner-monologue voice while injecting **zero** saved AI memory/profile trivia—working cleanly for your own thoughts, someone else's situation, or a passing observation.
- **Amplified timeline & outcome:** Follows both the intermediate process and the final consequence all the way to the stinging (or wildly over-planned) end state.
- **Unscripted length & rhythm:** From dry 1-line reads to full multi-beat monologues, in **English** or **Vietnamese** automatically.

---

## Examples

### Tiếng Việt — Suy diễn tự nhiên từ tâm lý tập thể (Ngữ cảnh trung tính)
**Prompt:** `/overthink Tôi tạo một hub để collect idea của mọi người trong team để phát triển app.`

> Gửi link vô channel xong, mọi người thả 👍 với 🔥 đầy bên dưới, rồi không ai điền. Ai cũng nghĩ để mai rảnh rồi ghi cho kỹ, mà cái "mai" đó thì không bao giờ tới. Hai tuần sau mở ra hub có đúng ba ý tưởng, hai cái là tự mình ghi mồi trước, cái còn lại là một người viết đại hai dòng cho mình đỡ quê. Rồi bên làm sản phẩm hỏi rất nhẹ nhàng: "Cái hub này có nối vô quy trình làm roadmap hiện tại không, hay ý tưởng mọi người vẫn gửi qua kênh cũ?" Tự nhiên từ chuyện muốn làm cái gì đó chung cho team lại thành ra như đang lấn sân qua việc người khác. Từ đó ai có ý gì hay vẫn nhắn thẳng chỗ cũ như trước, tới quý sau có đúng một ý nằm trong hub từ hồi đầu lại được đưa vào roadmap qua đường khác dưới tên người khác — còn cái link hub vẫn nằm im trên thanh bookmark, lâu lâu chỉ còn đúng một mình người tạo bấm mở ra coi.

### Tiếng Việt — Phóng đại tích cực / "Delulu" (Tín hiệu nhỏ xíu)
**Prompt:** `/overthink Mới đăng thử cái side project làm chơi cuối tuần lên mạng mà tự nhiên có 3 người lạ vào hỏi mua bản Pro luôn.`

> Mới quăng lên chưa kịp viết nổi trang giới thiệu đàng hoàng mà đã có ba người lạ tự nhắn hỏi chỗ trả tiền, tức là cái nỗi đau này ngoài kia đang có cả ngàn người âm thầm chịu đựng mà chưa ai giải quyết tới nơi tới chốn. Cuối tuần gắn cổng thanh toán xong kiểu gì cũng bắt đầu có đơn rỉ rả mỗi sáng thức dậy, vài tuần nữa lọt mắt một người có tiếng trong ngành share lại là lượng đăng ký tăng dựng đứng vượt luôn lương đi làm hằng tháng. Tới lúc đó lại phải lọ mọ tìm hiểu thủ tục mở pháp nhân đóng thuế, tập từ chối khéo mấy lời mời mua lại giá rẻ, rồi ngồi soạn trước trong đầu bài thông báo nghỉ việc sao cho vừa chân thành vừa khiêm tốn để ngày cuối ở công ty không ai thấy mình đổi đời nhanh quá mà chạnh lòng.

### English — Third-Party Observation (Causal Workplace Deduction)
**Prompt:** `/overthink A coworker who never dresses up suddenly came into the office on a Tuesday wearing a full blazer and took a 45-minute "dentist appointment" at 11 AM.`

> Nobody puts on a structured blazer for an 11 AM cavity filling—that's a final-round interview three blocks away, timed right before lunch so nobody notices the extra fifteen minutes of commute. In about ten days a very polite calendar invite titled "Quick Catch-Up" is landing on their manager's schedule, followed two weeks later by a farewell thread full of heart emojis while the rest of the team quietly realizes nobody is backfilling the headcount and their orphaned quarterly OKRs are about to get "temporarily redistributed" across everyone left standing.

### English — Positive Escalation (Tiny Signal)
**Prompt:** `/overthink The VP casually reacted with a fire emoji on my slide deck in the public channel.`

> A public fire emoji from an executive who barely types three words a month doesn't just vanish—every director in that channel just mentally updated where my name sits on the talent radar. Tonight that deck gets forwarded into a leadership prep folder without me even knowing, next month I'm getting pulled into a cross-functional room two levels above my pay grade "just to share perspective," and by mid-year I'm going to be stuck trying to look casual while negotiating scope on a flagship initiative I accidentally inherited off one good slide.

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
