## 2026-06-13 - Bilingual RTL Accessibility in Markdown

**Learning:** GitHub's automatic anchor generation for bilingual headings containing non-ASCII characters (Arabic) and HTML tags (ARIA spans) preserves characters but strips symbols, often requiring trailing dashes (e.g., '#دليلك-dlelk-'). Additionally, wrapping RTL content in '<div dir="rtl" lang="ar">' requires blank lines inside for Markdown to render correctly.

**Action:** Always verify generated anchor IDs for complex headings and ensure 'div' wrappers don't break Markdown parsing by maintaining proper spacing.

## 2026-06-13 - Navigation Tips via GitHub Alerts

**Learning:** Using GitHub Alert syntax (e.g., `> [!TIP]`) provides a distinct visual style that improves scannability for navigation instructions in bilingual documentation compared to standard blockquotes or plain text.

**Action:** Use GitHub Alerts to orient users in multi-language READMEs, helping them find their preferred language section quickly.

## 2026-06-13 - Bilingual Table of Contents using Disclosure Widgets

**Learning:** Implementing a bilingual Table of Contents using the HTML `<details>` and `<summary>` tags provides a compact, non-intrusive navigation mechanism that respects vertical space while offering immediate access to specific sections in both languages.

**Action:** Use disclosure widgets (`<details>`) for TOCs in documentation-heavy repositories to balance information density and accessibility.

## 2026-06-13 - Fine-grained Language Attributes for Screen Readers

**Learning:** Using explicit `<span lang="en">` and `<span lang="ar">` attributes within mixed-language blocks (like GitHub Alerts or `<summary>` tags) ensures that screen readers use the correct pronunciation for each language segment, preventing "accent" issues in assistive technology.

**Action:** Wrap translated segments in `<span lang="...">` when they appear in a block dominated by another language or a neutral container.
