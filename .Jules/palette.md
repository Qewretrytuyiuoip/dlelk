# Palette's Journal - Critical UX Learnings

This journal is used to record critical UX and accessibility insights, reusable patterns, or rejected changes.

## 2026-06-05 - Accessible Bilingual Documentation Pattern

**Learning:** For bilingual (Arabic/English) Markdown documentation, using `<div dir="rtl" lang="ar">` is essential for correct RTL rendering. However, blank lines must surround the inner Markdown content to ensure the parser treats it as Markdown rather than raw HTML. Additionally, wrapping emojis in `<span>` with `role="img"` and `aria-label` ensures they are accessible to screen readers.
**Action:** Always use the `div` wrapper with blank lines for RTL blocks and provide ARIA labels for all informative or decorative emojis in documentation.
