# Palette's Journal - Critical UX & Accessibility Learnings

This journal records critical UX and accessibility insights discovered during the development of Jules.

## 2026-05-28 - Bilingual & Accessible Documentation
**Learning:** For users in different locales, providing localized documentation with proper RTL (Right-to-Left) support and semantic emoji descriptions ensures a welcoming and inclusive entry point.
**Action:** Always wrap Arabic content in `<div dir="rtl">` and use `<span role="img" aria-label="...">` for emojis in Markdown to support screen readers.
