## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-21 - Redundant Bilingual Link Titles

**Learning:** Including `title` attributes on bilingual jump links (e.g., `[Jump to Arabic / انتقل للعربية](#...)`) that merely repeat the link text is redundant and potentially confusing for screen reader users, especially when the text contains mixed languages. Screen readers already announce the link's accessible name, and redundant titles can lead to double announcements. Explicit `lang` tagging of segments within the link text provides better pronunciation than a single mixed-language title.

**Action:** Avoid using `title` attributes for bilingual navigation links unless they provide unique, non-redundant information. Rely on semantic inner HTML with `lang` attributes for accessible multi-language link names.
