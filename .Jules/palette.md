## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-27 - Granular Language Tagging in Bilingual Navigation

**Learning:** In bilingual documentation where English and Arabic are mixed inline (especially in navigation links and tips), wrapping the English segments in `<span lang="en">` is crucial. It prevents screen readers in RTL mode from attempting to pronounce English words using Arabic phonetics, ensuring a smooth and accurate auditory experience for all users.

**Action:** Always apply granular `<span lang="...">` tags to individual text segments within mixed-language jump links and instructional alerts.
