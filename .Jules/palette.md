## 2026-05-31 - Bilingual Accessible Documentation
**Learning:** Providing documentation in the user's native language with proper RTL support and accessibility markers (like ARIA labels on emojis) significantly improves onboarding UX for global users.
**Action:** Always include jump links and `<div dir="rtl">` for Arabic content, and wrap emojis in `<span role="img" aria-label="...">` tags.
