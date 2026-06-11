## 2026-06-10 - Bilingual README Accessibility

**Learning:** When creating bilingual documentation (English/Arabic), wrapping Arabic content in `<div dir="rtl" lang="ar">` ensures correct text rendering and screen reader language identification. Additionally, ARIA labels for emojis should be localized to the section's language (e.g., Arabic labels for the Arabic section) to provide a fully accessible experience for all users. GitHub's anchor generation for headings with Arabic characters and symbols requires careful construction of jump links (e.g., `#dlelk--دليلك-`).

**Action:** Always use semantic HTML tags for RTL content and localized ARIA labels in bilingual documentation. Verify GitHub-specific anchor behavior for complex headings.
