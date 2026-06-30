## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-27 - Standardizing Bilingual Navigation & Reducing Noise

**Learning:** Standardizing jump links to be fully bilingual (e.g., `[English / Arabic]`) with granular language tags ensures a consistent experience for all users. Removing redundant `title` attributes on these links further reduces screen reader noise, as the inner HTML already provides sufficient accessible context for both languages.

**Action:** Always provide bilingual labels for navigation links in multi-language docs and avoid redundant `title` attributes that merely repeat the link text.

## 2026-06-30 - Enhancing Documentation Scannability and Name Hierarchy

**Learning:** Including translations in parentheses within English section headings (e.g., `## Heading (Translation)`) improves scannability for multi-language users by providing immediate context. Furthermore, in bilingual name formatting (e.g., `**Primary** (Secondary)`), bolding only the primary name establishes a clearer visual hierarchy and emphasizes the current section's language.

**Action:** Standardize bilingual headings with parenthetical translations and use selective bolding for name transliterations to improve document flow and visual hierarchy.
