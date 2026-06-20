## 2026-06-13 - Bilingual Markdown & A11y Masking

**Learning:** Accessible bilingual documentation requires specific handling of RTL text (wrapping in `<div dir="rtl" lang="ar">` with blank lines), GitHub anchor generation (trailing dashes for complex headings), and screen reader noise reduction (masking decorative symbols like arrows with `<span aria-hidden="true">`).

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive and navigable for all users.

## 2026-06-13 - Transliteration Consistency & Technical RTL Masking

**Learning:** Maintaining consistent transliterations (e.g., adding Arabic names in English sections) and wrapping technical code blocks in `<div dir="ltr" lang="en">` when nested in RTL blocks ensures both cultural UX parity and technical accessibility.

**Action:** Always provide the non-primary language's transliteration for proper names and explicitly isolate technical snippets from document-level RTL directionality.
