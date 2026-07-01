
**Learning:** Standardizing jump links to be fully bilingual (e.g., `[English / Arabic]`) with granular language tags ensures a consistent experience for all users. Removing redundant `title` attributes on these links further reduces screen reader noise, as the inner HTML already provides sufficient accessible context for both languages.

**Action:** Always provide bilingual labels for navigation links in multi-language docs and avoid redundant `title` attributes that merely repeat the link text.

## 2026-07-01 - Anchor Refinement & Visual Hierarchy
**Learning:** GitHub anchors for headings with parentheses do not include a trailing dash. Only the primary language name should be bolded in bilingual proper name references for clear visual hierarchy.
**Action:** Avoid trailing dashes in internal links for parenthesized headings and use 'Primary** (Secondary)' bolding pattern.
