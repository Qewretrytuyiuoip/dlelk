## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-27 - Standardizing Bilingual Navigation & Reducing Noise

**Learning:** Standardizing jump links to be fully bilingual (e.g., `[English / Arabic]`) with granular language tags ensures a consistent experience for all users. Removing redundant `title` attributes on these links further reduces screen reader noise, as the inner HTML already provides sufficient accessible context for both languages.

**Action:** Always provide bilingual labels for navigation links in multi-language docs and avoid redundant `title` attributes that merely repeat the link text.

## 2026-07-01 - Precision Anchors in Symmetrical Bilingual Docs

**Learning:** Symmetrical bilingual headings (e.g., providing translations in parentheses) generate complex GitHub anchors that include both language segments and inner HTML tags. To ensure functional internal navigation, jump links must precisely match these generated IDs (e.g., '#dlelk-your-guide--دليلك' for a heading with mixed English/Arabic and spans).

**Action:** Always verify generated heading IDs when implementing symmetrical bilingual headers to prevent broken internal links.

## 2026-07-03 - Symmetrical TOCs and Consistent Name Formatting

**Learning:** Symmetrical Table of Contents entries that provide parenthetical translations for both language links (e.g., `[English (Arabic)] / [Arabic (English)]`) significantly improve scannability for multi-language users. Similarly, consistently appending English transliterations to proper names in Arabic sections (following the "Primary (Secondary)" pattern) maintains visual hierarchy and reduces cognitive load by providing immediate context across language barriers.

**Action:** Ensure both Table of Contents links and proper name mentions are symmetrically formatted with translations in bilingual documentation.
