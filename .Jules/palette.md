## 2026-06-06 - GitHub Markdown Anchor Generation for Bilingual Headings

**Learning:** GitHub's automatic anchor generation for headings containing Arabic and English characters (e.g., `## دليلك (Dlelk)`) preserves Arabic characters but strips HTML tags and symbols, resulting in anchors like `#دليلك-dlelk`.
**Action:** Always verify generated anchors for bilingual headings to ensure internal navigation links (jump links) function correctly.
