## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-25 - Screen Reader Optimization for Bilingual Links

**Learning:** Screen readers typically do not support language-specific voice switching for 'title' attributes. Removing redundant 'title' attributes from bilingual internal jump links prevents double announcements and ensures correct pronunciation when using 'lang' attributes on inner HTML. Standardizing footer navigation to be fully bilingual (e.g., [Back to top / الرجوع للأعلى]) with hidden decorative symbols provides a more inclusive and less cluttered experience.

**Action:** Avoid 'title' attributes on links with mixed-language inner HTML; use 'lang' tags within link text for a11y and bilingual labels for consistency.
