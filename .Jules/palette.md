## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-13 - Bilingual Navigation & Link Accessibility

**Learning:** Redundant `title` attributes on bilingual jump links can cause screen readers to announce the destination twice, often in a confusing mix of languages. Relying on accessible inner HTML (with appropriate `lang` tags) provides a cleaner experience and better compatibility with assistive technologies.

**Action:** Prefer descriptive, accessible inner HTML over `title` attributes for internal navigation links in bilingual documents.
