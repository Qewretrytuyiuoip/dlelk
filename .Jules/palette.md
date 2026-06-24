## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-21 - Proper Name Consistency in Bilingual Docs

**Learning:** In bilingual documentation, providing the original name alongside the transliteration (e.g., Arabic (English)) improves clarity. However, to maintain visual hierarchy and prevent screen reader confusion, only the name in the section's primary language should be bolded (e.g., '**جولز** (<span lang="en">Jules</span>)'). This avoids over-emphasizing secondary language context.

**Action:** Apply consistent bolding patterns to transliterated names, ensuring the primary language version carries the visual weight.
