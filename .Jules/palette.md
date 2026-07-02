## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-27 - Standardizing Bilingual Navigation & Reducing Noise

**Learning:** Standardizing jump links to be fully bilingual (e.g., `[English / Arabic]`) with granular language tags ensures a consistent experience for all users. Removing redundant `title` attributes on these links further reduces screen reader noise, as the inner HTML already provides sufficient accessible context for both languages.

**Action:** Always provide bilingual labels for navigation links in multi-language docs and avoid redundant `title` attributes that merely repeat the link text.

## 2026-07-01 - Standardizing Bilingual Headings & Anchor Consistency

**Learning:** GitHub's automatic anchor generation for headings with Arabic characters and HTML tags preserves non-ASCII characters but strips symbols and tags; however, unlike standard English headings, it does not typically add trailing dashes for parenthesized text (e.g., '#دليلك-dlelk' for '## دليلك (Dlelk)'). Standardizing bilingual section headings with parenthetical translations (e.g., '### Quick Start (البداية السريعة)') maintains document consistency but requires careful anchor verification.

**Action:** Omit trailing dashes when creating internal jump links for bilingual headings containing parentheses or HTML tags to ensure correct navigation.
