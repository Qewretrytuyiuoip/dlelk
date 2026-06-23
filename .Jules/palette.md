## 2026-06-13 - Bilingual A11y & Visual Consistency

**Learning:** Accessible bilingual documentation requires specific handling of RTL text, GitHub anchor generation, and screen reader noise reduction. Masking decorative separators (like `/` or `|`) with `<span aria-hidden="true">` reduces announcement clutter. Additionally, wrapping technical blocks in `<div dir="ltr" lang="en">` when nested inside RTL sections ensures correct text direction and language identification for screen readers. Proper name transliteration (e.g., Jules -> جولز) maintains visual and cultural consistency across sections.

**Action:** Combine semantic HTML attributes with Markdown to ensure documentation is inclusive, navigable, and consistently localized for all users.

## 2026-06-21 - Granular Language Tagging in Bilingual Documentation

**Learning:** In bilingual documentation where English and Arabic are mixed within a single line (like Navigation Tips or Tables of Contents), wrapping the English segments in `<span lang="en">` prevents screen readers from attempting to read English words with Arabic phonetics (or vice versa) when the document or section level language is set. Removing redundant `title` attributes on these links further reduces verbosity, as the `lang`-tagged inner HTML already provides the necessary context for accessible pronunciation.

**Action:** Apply granular `<span lang="...">` tags to all multi-language inline elements and avoid `title` attributes on links that already contain descriptive, accessible inner HTML.
