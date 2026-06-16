## 2026-06-13 - Bilingual RTL Accessibility in Markdown

**Learning:** GitHub's automatic anchor generation for bilingual headings containing non-ASCII characters (Arabic) and HTML tags (ARIA spans) preserves characters but strips symbols, often requiring trailing dashes (e.g., '#دليلك-dlelk-'). Additionally, wrapping RTL content in '<div dir="rtl" lang="ar">' requires blank lines inside for Markdown to render correctly.

**Action:** Always verify generated anchor IDs for complex headings and ensure 'div' wrappers don't break Markdown parsing by maintaining proper spacing.

## 2026-06-13 - Navigation Tips via GitHub Alerts

**Learning:** Using GitHub Alert syntax (e.g., `> [!TIP]`) provides a distinct visual style that improves scannability for navigation instructions in bilingual documentation compared to standard blockquotes or plain text.

**Action:** Use GitHub Alerts to orient users in multi-language READMEs, helping them find their preferred language section quickly.

## 2026-06-16 - Bilingual Table of Contents UX

**Learning:** Implementing a bilingual Table of Contents using the HTML '<details>' and '<summary>' tags provides a compact, accessible navigation pattern that allows users to quickly jump to their preferred language section without cluttering the initial view. Standardizing headings with translated sub-titles (e.g., 'البداية السريعة (Quick Start)') further improves scannability for multi-language audiences.

**Action:** Use collapsible bilingual Table of Contents in documentation-heavy repositories to balance information density and accessibility.
