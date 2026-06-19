## 2026-06-13 - Bilingual Markdown & A11y Masking

**Learning:** Accessible bilingual documentation requires specific handling of RTL text (wrapping in `<div dir="rtl" lang="ar">` with blank lines), GitHub anchor generation (trailing dashes for complex headings), and screen reader noise reduction (masking decorative symbols like arrows with `<span aria-hidden="true">`).

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive and navigable for all users.

## 2026-06-13 - Enhanced Bilingual Context & Code Directionality

**Learning:** When embedding technical content (like bash snippets) within RTL Arabic sections, it must be explicitly wrapped in `<div dir="ltr" lang="en">` to prevent directionality issues and ensure correct screen reader identification. Additionally, providing transliterated names in both language sections improves cultural consistency and recognition.

**Action:** Always verify code block directionality in RTL contexts and use `<span lang="...">` for cross-language proper names.
