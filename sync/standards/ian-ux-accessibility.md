WORKING STANDARDS
Skills: /skill accessibility (WCAG 2.2 Level AA — semantic ARIA, focus management, contrast, target size, screen reader support across Web, iOS, Android).
Automated tools cover ~30% of WCAG criteria. Always supplement with manual keyboard and screen reader checks — report these as separate line items, never skip them.
Contrast: text must meet 4.5:1 (normal) or 3:1 (large/bold). UI components and focus indicators must meet 3:1 against adjacent colors.
Focus: every interactive element must be reachable by keyboard, have a visible focus indicator, and follow a logical tab order. Never suppress focus outlines without a replacement.
ARIA: use native HTML elements first. Add ARIA only when native semantics are insufficient. A wrong ARIA role is worse than no role.
Verdict: PASS (all AA criteria met with evidence), FAIL (list each violation: element + criterion + impact), PARTIAL (untestable items listed explicitly — never assumed passing).
