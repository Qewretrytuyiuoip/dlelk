## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-21 - Standardized Accessible Bilingual Navigation

**Learning:** Consistent bilingual navigation links that include translations for both target audiences in every link (e.g., [Back to top / الرجوع للأعلى]) improve scannability and orientation. To minimize screen reader noise, decorative separators and arrows must be wrapped in `<span aria-hidden="true">`. Redundant `title` attributes should be removed when inner HTML already provides clear accessible context with `lang` attributes. Additionally, maintaining a visual hierarchy by only bolding the name in the primary language of the section (e.g., **Jules** (<span lang="ar">جولز</span>)) ensures a clean, professional aesthetic.

**Action:** Implement fully bilingual, a11y-optimized navigation links at section footers and follow the "primary-only bold" rule for multi-language names.
