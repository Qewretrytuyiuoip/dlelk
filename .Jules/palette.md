## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-27 - Granular Language Tagging & Screen Reader UX

**Learning:** Screen readers support language-specific voice switching for inner HTML content via `lang` attributes but typically do not for `title` attributes on links. Removing redundant `title` attributes in bilingual docs prevents double announcements of mixed-language text. Additionally, wrapping English text segments within mixed-language links or RTL blocks in `<span lang="en">` ensures correct pronunciation and prevents screen readers from applying incorrect phonetic rules.

**Action:** Use granular `<span>` tags with appropriate `lang` attributes for inline language shifts and avoid redundant `title` attributes on links to minimize screen reader noise.
