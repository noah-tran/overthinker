# Overthinker

> A zero-code Claude & ChatGPT/Codex plugin that snowballs any situation—yours, someone else's, or a passing observation—into a deadpan, wildly amplified positive or negative real-world domino chain, with zero personal-memory bleed and zero therapy-speak.

Real overthinking doesn't stop at a mild guess—and it doesn't just happen to your own problems either. One friend quietly archiving Instagram photos turns into a full forensic breakup theory, one dry *"ok."* text spirals into workplace exile, and one tiny compliment spirals into mentally planning how to stay humble once you're rich.

**Overthinker** calibrates dynamically to every prompt:
- **100% neutral, self-contained context:** Never injects your saved AI memory, profile, or workspace details into its hypotheses—works seamlessly whether you're overthinking your own moment, **someone else's drama**, or a random everyday scene.
- **Locks onto the prompt's exact context** and blows both the **domino process** and **final outcome** wide open (~9.5/10 real-world escalation, zero impossible sci-fi leaps).
- **Positive OR negative spirals:** Catastrophizes friction and sketchy signals, or wildly over-extrapolates tiny wins and green flags into grand future plans.
- **Unscripted length & rhythm:** From razor-sharp 1-line reads to breathless multi-beat spirals, in **English** or **Vietnamese** automatically.

---

## Examples

### Tiếng Việt — Chuyện của người khác / Phóng đại tiêu cực
**Prompt:** `/overthink Thằng bạn thân tự nhiên ẩn hết ảnh chụp chung với người yêu trên Instagram nhưng hỏi thì bảo không có gì đâu.`

> Mở miệng bảo "không có gì" mà tay đã lẳng lặng ẩn sạch ảnh đôi thì 100% là vừa có một trận cãi nhau chí mạng chạm đúng vạch đỏ rồi, chỉ là chưa ai chịu nói chữ chia tay trước cho đỡ mang tiếng phũ thôi. Kiểu này hai bên đang vào thế chiến tranh lạnh xem ai lì hơn, xong vài bữa nữa một trong hai người đi cà phê xả stress với "bạn khác giới chỉ nói chuyện hợp gu", người kia soi thấy story bóng gió là bùng nổ thành drama đấu tố dài tập kéo cả hội bạn chung vào thế phải chọn phe, cuối năm đám cưới dự định coi như bay màu còn nhóm bạn thân tan đàn xẻ nghé không ai dám rủ ai đi nhậu nữa.

### Tiếng Việt — Phóng đại tích cực / "Delulu" (Tín hiệu nhỏ xíu)
**Prompt:** `/overthink Quán bún bò mới mở đầu hẻm sáng nay tự nhiên có một ông nhìn giống food reviewer tới quay clip gật gù lia lịa.`

> Quả gật gù lia lịa trước ống kính này mà lên sóng TikTok tối nay ăn xu hướng triệu view là sáng mai nguyên con hẻm kẹt cứng shipper đứng xếp hàng lấy số từ 6 giờ sáng cho coi. Tới tháng sau chủ quán không kịp múc nước lèo phải thuê thêm mặt bằng hai căn kế bên đập thông tường, cuối năm đóng gói công thức bán nhượng quyền thương hiệu khắp thành phố rồi lên báo chia sẻ hành trình khởi nghiệp từ một nồi nước hầm xương đầu hẻm luôn chứ đùa.

### English — Third-Party Situation / Negative Escalation
**Prompt:** `/overthink A coworker who never dresses up suddenly came into the office on a Tuesday wearing a full blazer and took a 45-minute "dentist appointment" at 11 AM.`

> Nobody wears a tailored blazer to get a cavity filled at 11 AM on a Tuesday—that is a final-round executive panel interview three blocks away. Within two weeks they're dropping a polite two-weeks' notice email, which is going to trigger an immediate domino wave of three other burned-out people on their team realizing the lifeboats are launching, leaving management scrambling in full panic mode while the remaining holdouts quietly inherit four people's workloads with a "temporary title adjustment" and zero extra pay.

### English — Positive Escalation (Tiny Signal)
**Prompt:** `/overthink My friend casually sent one cold email pitching an idea and the CEO replied "Interesting, let's chat Thursday" within four minutes.`

> A four-minute reply directly from a CEO's inbox means that email landed right in the middle of an active board-level headache they were already desperate to throw budget at. Thursday's "quick chat" is turning straight into a custom consulting retainer on the spot, within six months they're getting acqui-hired to run an entire new division with a signing bonus they don't even know how to park safely, and by next summer the rest of the group chat will have to book thirty minutes through an executive assistant just to grab iced coffee with them.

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

- **Slash command:** `/overthink <any situation—yours, a friend's, a coworker's, or a random scene>`
- **Natural chat:** Share a situation, subtle flex, or ambiguous moment naturally in English or Vietnamese, and the skill triggers automatically.

## Architecture

- Zero code, zero dependencies, zero background tokens.
- Pure Markdown skill manifest for Claude Code, Claude, and ChatGPT/Codex plugin ecosystems.

## License

MIT
