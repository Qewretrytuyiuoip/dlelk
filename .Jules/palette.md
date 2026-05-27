## 2025-05-27 - [Bilingual Documentation Accessibility]
**Learning:** For repositories targeting bilingual (Arabic/English) users, standard Markdown doesn't handle RTL alignment or screen reader accessibility for emojis by default.
**Action:** Always wrap Arabic content in `<div dir="rtl">` with surrounding blank lines for correct rendering, and use `<span role="img" aria-label="...">` for emojis to ensure a fully inclusive experience.
