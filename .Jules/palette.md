## 2026-06-21 - LTR Overrides in RTL Documentation

**Learning:** When technical snippets (like code blocks or URLs) appear within an RTL-directed container (e.g., `<div dir="rtl" lang="ar">`), they can suffer from incorrect text directionality and screen reader confusion. Wrapping these segments in a `<div dir="ltr" lang="en">` with appropriate spacing ensures they are rendered and announced correctly as English/technical content.

**Action:** Always wrap code blocks in a dedicated LTR container when they are nested inside an RTL section to preserve accessibility and readability.
