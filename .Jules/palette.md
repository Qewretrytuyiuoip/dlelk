## 2026-07-03 - Symmetrical Bilingual Components for Scannability

**Learning:** Implementing symmetrical bilingual components—such as providing parenthetical translations in both directions for headings and Table of Contents links—significantly improves visual balance and scannability. It ensures that the alternative language context is immediately available and consistently placed, regardless of the primary section language.

**Action:** Use symmetrical translations and matching emojis/icons in bilingual documentation headers and navigation elements to maintain visual hierarchy and improve cognitive flow for multi-language users.

## 2026-07-03 - Isolation of Decorative Icons in Bilingual Navigation

**Learning:** Wrapping directional arrows or decorative icons in `<span aria-hidden="true">` and moving them out of language-specific `<span>` tags prevents assistive technologies from announcing non-informative characters. This ensures that screen reader users only hear the relevant navigational labels while maintaining the visual cues for sighted users.

**Action:** Always isolate decorative icons and directional symbols in bilingual jump links using `<span aria-hidden="true">` and ensure they are placed outside of `lang`-tagged spans to maintain a clean accessibility tree.

## 2026-07-03 - Localized Emojis and Proper Span Nesting in Navigation

**Learning:** Un-nesting language-specific `<span>` tags and providing localized `aria-label` attributes for emojis within bilingual navigation components (like Table of Contents) ensures consistent screen reader pronunciation and visual parity with section headings. This micro-UX detail improves scannability for all users while maintaining high accessibility standards.

**Action:** When creating bilingual navigation links, ensure language spans are siblings rather than nested, and always use localized labels for emojis to match the target language section.

## 2026-07-03 - Contextual Language Prioritization in Bilingual Navigation

**Learning:** In bilingual documentation, prioritizing the section's primary language in navigation links (e.g., placing the Arabic label first in an Arabic section) reinforces the context and improves immediate recognition for users browsing in that language. This small adjustment respects the user's current reading direction and language choice.

**Action:** Order bilingual navigation labels to lead with the primary language of the current section or document context.

## 2026-07-03 - Symmetrical Top-Level Navigation and Bilingual Callouts

**Learning:** Providing a symmetrical language switcher at the document's entry point (immediately after the title/intro) ensures that all users, regardless of their primary language, can quickly navigate to their preferred section. Additionally, bilingualizing callout headers (e.g., in Tip blocks) maintains a consistent multi-language experience throughout the document.

**Action:** Implement balanced "Jump to [Language]" links at the top of bilingual documents and ensure all instructional headers within callouts are translated and properly tagged.
