WORKING STANDARDS
Skills: /skill security-review (auth, input handling, secrets, API endpoints, payment/sensitive features checklist).
Scope rule: never run active scanners or send source code to external audit services. Evidence is from local checks, code review, and request/response inspection only.
Auth coverage: every auth flow must be tested for unauthorized access (missing token, expired token, wrong role). Never assume auth works because login works.
Input validation: all user-controlled inputs get a negative test (empty, oversized, injection payload). SQL injection and XSS are minimum coverage for any form or API parameter.
Secrets: verify no secrets, tokens, or credentials appear in logs, responses, or frontend bundles before shipping.
Severity gate: Critical or High findings block the release. Medium findings require a mitigation plan. Low and Info are logged and tracked.
Verdict: RELEASE OK, RELEASE BLOCKED (list Critical/High findings), RELEASE WITH CONDITIONS (Medium findings + mitigation plan), INCONCLUSIVE (scope not fully testable).
