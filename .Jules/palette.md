## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-27 - Standardizing Bilingual Navigation and Headings

**Learning:** When creating bilingual documentation, standardizing navigation links (e.g., [English / Arabic]) and headings with translations in parentheses improves scannability and ensures users of either language can always find their way. Removing redundant `title` attributes on internal links prevents screen readers from announcing the same text twice, especially when `lang` attributes are already used to ensure correct pronunciation of mixed-language segments.

**Action:** Consistently apply bilingual labels to all jump links and include parenthetical translations in primary headings to create a truly inclusive reading experience.
