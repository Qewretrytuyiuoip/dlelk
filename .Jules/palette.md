## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-25 - Bilingual Visual Hierarchy

**Learning:** In bilingual (Arabic/English) documentation, the preferred format for proper names is 'Primary (Secondary)' (e.g., '**Jules** (<span lang="ar">جولز</span>)' in English sections). Only the primary language name should be bolded to maintain visual hierarchy and consistency. This avoids over-emphasizing translated terms that are secondary to the current section's language.

**Action:** Apply the 'only primary name bolded' rule to all bilingual name mentions in the README and future documentation.
