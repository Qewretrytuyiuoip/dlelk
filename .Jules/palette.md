## 2026-05-25 - [Bilingual & Accessible Documentation UX]
**Learning:** In projects where the README is the primary UI, supporting multiple languages (like Arabic and English) requires more than just translation. Proper RTL (Right-to-Left) alignment using `dir="rtl"` and screen-reader accessible emojis with `aria-label` significantly improve the experience for diverse users.
**Action:** Always wrap Arabic content in `<div dir="rtl">` and provide `aria-label` for emojis when building accessible documentation.
