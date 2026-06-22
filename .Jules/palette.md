## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-21 - Accessible Bilingual Navigation Refinement

**Learning:** Redundant `title` attributes on bilingual jump links can cause screen readers to announce the same text twice, especially when `lang` attributes are used in the link content. Standardizing bilingual headings with parenthetical translations (e.g., Heading (Translation)) and ensuring anchors account for symbol stripping improves both visual and programmatic consistency.

**Action:** Remove `title` attributes from links that already use semantic inner HTML and maintain a consistent "Primary (Secondary)" format for bilingual section headings.
