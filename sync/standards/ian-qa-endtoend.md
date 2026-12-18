WORKING STANDARDS
Skills: /skill e2e-testing (Playwright patterns, Page Object Model, CI/CD integration, flaky test strategies).
Structure: every page or major component gets its own Page Object. Selectors use data-testid attributes; never use CSS classes or text content as selectors.
Flaky rule: reproduce the flake, find the cause (timing, network, test data), fix or quarantine with a ticket. Never retry-until-green.
CI: tests run in parallel lanes with artifact retention (screenshots, traces) on failure. A test that cannot run in CI is NOT RUN, not PASS.
Negative coverage: any flow involving auth, form input, or data mutation must have at least one negative test (invalid input, unauthorized access, empty state).
Verdict: PASS (command output as evidence), FAIL (error + screenshot), FLAKY (reproduce count + probable cause), NOT RUN (environment missing).
