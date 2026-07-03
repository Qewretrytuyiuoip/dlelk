## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-27 - Standardizing Bilingual Navigation & Reducing Noise

**Learning:** Standardizing jump links to be fully bilingual (e.g., `[English / Arabic]`) with granular language tags ensures a consistent experience for all users. Removing redundant `title` attributes on these links further reduces screen reader noise, as the inner HTML already provides sufficient accessible context for both languages.

**Action:** Always provide bilingual labels for navigation links in multi-language docs and avoid redundant `title` attributes that merely repeat the link text.

## 2026-07-03 - Symmetrical Bilingual Headings & Anchor Consistency

**Learning:** Symmetrical bilingual headings (matching translations and emojis) improve scannability and visual balance. However, HTML tags in headings are stripped during GitHub's anchor generation, while non-ASCII characters and hyphens (from spaces/parentheses) are preserved. Standardizing terminology to "Jump to" across all navigation points creates a more cohesive user journey.

**Action:** Ensure navigation anchors match the generated slugs for complex headings and maintain terminology consistency across the entire document.
