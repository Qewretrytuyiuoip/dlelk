## 2026-06-13 - Bilingual RTL Accessibility in Markdown

**Learning:** GitHub's automatic anchor generation for bilingual headings containing non-ASCII characters (Arabic) and HTML tags (ARIA spans) preserves characters but strips symbols, often requiring trailing dashes (e.g., '#دليلك-dlelk-'). Additionally, wrapping RTL content in '<div dir="rtl" lang="ar">' requires blank lines inside for Markdown to render correctly.

**Action:** Always verify generated anchor IDs for complex headings and ensure 'div' wrappers don't break Markdown parsing by maintaining proper spacing.
