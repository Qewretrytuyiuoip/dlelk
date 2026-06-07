## 2026-06-06 - GitHub Markdown Anchor Generation for Bilingual Headings
**Learning:** GitHub's automatic anchor generation for headings containing Arabic and English characters preserves Arabic characters but strips HTML tags and symbols. For example, `## دليلك (Dlelk)` becomes `#دليلك-dlelk`.
**Action:** Always verify generated anchors for bilingual headings to ensure internal navigation links (jump links) function correctly.
