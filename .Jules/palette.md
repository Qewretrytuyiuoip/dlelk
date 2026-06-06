## 2026-06-06 - Accessible Bilingual Documentation
**Learning:** For bilingual repositories (Arabic/English), the README serves as the primary interface. Ensuring accessibility through RTL markers (`dir="rtl"`), language attributes (`lang="ar"`), and ARIA labels for emojis is a critical micro-UX improvement that enhances the experience for all users.
**Action:** Always wrap Arabic content in `<div dir="rtl" lang="ar">` and provide `aria-label` for emojis using `<span role="img" aria-label="...">`.
