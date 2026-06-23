## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-21 - Accessible Bilingual Navigation Links
**Learning:** Redundant `title` attributes on links that duplicate the link text create unnecessary noise for screen reader users. In bilingual documentation, it is more effective to use clear, multi-language link text wrapped in appropriate `<span lang="...">` tags, as screen readers can switch voices for inner HTML but not for `title` attributes.
**Action:** Remove `title` attributes when they mirror the link text and ensure navigation links are consistently bilingual to support all users.
