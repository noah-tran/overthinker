# Overthinker

> A zero-code Claude & ChatGPT/Codex plugin that voices your inner overthinker—snowballing tiny moments into massive (yet terrifyingly possible) negative catastrophes or full-blown positive "delulu" life plans, with zero advice and zero therapy-speak.

Real overthinking doesn't stop at a mild worry—and it isn't always negative either. One dry *"ok."* text spirals into social exile, while one casual compliment spirals into mentally spending money you haven't earned yet and planning how to stay humble when you're famous.

**Overthinker** calibrates dynamically to every prompt:
- **Locks onto your prompt's exact context** and blows both the **domino process** and **final outcome** wide open (~9.5/10 real-world escalation, zero impossible sci-fi leaps).
- **Positive OR negative spirals:** Catastrophizes friction and ambiguity, or wildly over-extrapolates tiny wins and promising signals into grand future plans.
- **Neutral-personal voice (~40% personal context / ~60% universal realism):** Feels eerily relatable without obsessively reciting your saved AI memory.
- **Unscripted length & rhythm:** From razor-sharp 1-line leaps to breathless multi-beat monologues, in **English** or **Vietnamese** automatically.

---

## Examples

### Tiếng Việt — Phóng đại tiêu cực (Tin nhắn cụt lủn lúc chiều muộn)
**Prompt:** `/overthink Sếp vừa nhắn đúng một câu "Sáng mai lên sớm anh trao đổi riêng xíu nhé" xong offline luôn.`

> Tầm này mà "trao đổi riêng" không kèm nội dung cộng thêm quả offline ngay lập tức để khỏi bị hỏi lại thì chắc chắn có biến lớn rồi. Khéo tuần trước mình xử lý sót một chi tiết nào đó bên phía khách hàng, bên kia không thèm báo trực tiếp cho mình mà leo thẳng lên phàn nàn với ban giám đốc, chiều nay sếp vừa bị gọi vào phòng họp chất vấn căng đét nên giờ mới gom hết hồ sơ chờ sáng mai đối chất một thể. Sáng mai bước vô phòng họp khéo có sẵn cả HR ngồi mở laptop chờ ghi biên bản, nhẹ thì bị rút toàn bộ quyền phụ trách dự án chính đẩy qua ngồi dọn việc tồn không tên tuổi, nặng thì ăn ngay cái lộ trình PIP thử thách 30 ngày rồi cuốn gói tìm việc mới đúng ngay mùa thị trường đóng băng tuyển dụng, bay sạch quỹ dự phòng nửa năm trong chớp mắt.

### Tiếng Việt — Phóng đại tích cực / "Delulu" (Một tín hiệu nhỏ xíu)
**Prompt:** `/overthink Mới đăng thử cái side project làm chơi cuối tuần lên mạng mà tự nhiên có 3 người lạ vào hỏi mua bản Pro luôn.`

> Mới đăng chưa kịp chạy quảng cáo đồng nào mà đã có tận 3 người lạ tự mò vào hỏi xuống tiền thì chứng tỏ mình vừa chạm trúng mỏ vàng nhu cầu thị trường mà chưa ai khai thác rồi. Đà này cuối tuần gắn cổng thanh toán xong khéo đơn nổ đều đặn mỗi ngày vài chục khách, tháng sau truyền miệng lan sang mấy cộng đồng nước ngoài là doanh thu recurring vượt gấp đôi lương cứng hiện tại. Tới quý sau chắc phải đau đầu tính chuyện mở công ty pháp nhân riêng, thuê kế toán thuế rồi tập dượt sẵn kịch bản ngồi viết tâm thư xin nghỉ việc sao cho khiêm tốn tinh tế mà không làm đồng nghiệp chạnh lòng, chưa kể phải đổi luôn chỗ ở có phòng làm việc cách âm riêng để tối còn họp với khách quốc tế cho ra dáng founder.

### English — Negative Escalation (Vague / Suspiciously Quiet Context)
**Prompt:** `/overthink Today at work has been suspiciously quiet and nobody has pinged me since 10 AM.`

> Six hours of radio silence on a weekday is never peace—that's an active containment zone. Either an emergency re-org meeting has been running behind closed doors all afternoon with everyone whose role survives next quarter, or somebody uncovered a quiet disaster in last week's release and spun up a private war-room channel specifically without me so they can audit my commits uninterrupted. By 9 AM tomorrow my calendar is going to magically clear itself of recurring meetings, half my shared doc permissions will quietly downgrade to View Only, and I'll be updating my resume over lukewarm coffee by Friday afternoon.

### English — Positive Escalation (Tiny Compliment / Signal)
**Prompt:** `/overthink The VP casually reacted with a fire emoji on my slide deck in the public channel.`

> A public fire emoji from a VP who barely types three words a month is basically an unofficial coronation. Everyone in leadership just saw my name co-signed at the executive level, which means my deck is definitely getting forwarded into the board prep folder tonight, and next month I'm getting pulled straight into leading the cross-org flagship initiative skipping two whole layers of middle management. Honestly I need to start pacing myself right now so when the fast-track promotion and equity refresh land mid-year, I don't accidentally let lifestyle creep talk me into signing a lease I have to work 70-hour weeks to maintain.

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

- **Slash command:** `/overthink <anything—a tiny win, an ominous text, or a full story>`
- **Natural chat:** Share a worry, subtle flex, or ambiguous moment naturally in English or Vietnamese, and the skill triggers automatically.

## Architecture

- Zero code, zero dependencies, zero background tokens.
- Pure Markdown skill manifest for Claude Code, Claude, and ChatGPT/Codex plugin ecosystems.

## License

MIT
