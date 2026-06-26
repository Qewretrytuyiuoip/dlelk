## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-25 - Standardizing Bilingual Navigation & Visual Hierarchy

**Learning:** Screen readers typically do not support language switching in `title` attributes; removing redundant `title` attributes while using `lang` attributes on inner HTML prevents double announcements and ensures correct pronunciation. Additionally, standardizing jump links to be fully bilingual (labels for both languages) and using `aria-hidden` for decorative separators creates a more inclusive and less cluttered experience. Refining visual hierarchy by bolding only the primary language name in bilingual mentions maintains clear focus and scannability.

**Action:** Always provide fully bilingual labels for primary navigation links, remove redundant `title` attributes on internal links, and ensure visual hierarchy (bolding) favors the primary language of the current section.
