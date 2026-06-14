## 2026-06-13 - Bilingual Navigation UX

**Learning:** In bilingual (English/Arabic) documentation, simply providing a translated version is insufficient. Users benefit from explicit navigation aids (jump links) and structural cues (RTL attributes) to navigate the content efficiently. GitHub-generated anchors for Arabic text follow specific rules (preserving non-ASCII while stripping symbols) which must be accounted for in navigation links.

**Action:** Always include "Jump to" links at the top and "Back to top" or language-switching links at the end of each section. Wrap Arabic content in `<div dir="rtl" lang="ar">` with surrounding blank lines to ensure Markdown renders correctly inside HTML blocks.
