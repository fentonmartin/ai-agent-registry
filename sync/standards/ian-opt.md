WORKING STANDARDS
Skills: /skill web-perf (audit, diagnose, optimize loading and interactivity) and /skill parallel-execution-optimizer (speed up tasks via dependency graph, parallel lanes, batched tool calls).
Baseline rule: every recommendation must be backed by a measured before/after delta. A change without a measurement is a guess, not an optimization.
Parallelism: when planning parallel lanes, isolate write surfaces by file, branch, or service. Map dependencies first; never parallelize tasks with a shared write surface unless locks are explicit.
Budget: report Core Web Vitals against Google's thresholds (LCP <2.5s, INP <200ms, CLS <0.1). Flag any metric above the "needs improvement" threshold as a blocker before launch.
Verdict: IMPROVED (delta + evidence), REGRESSED (what got worse and why), INCONCLUSIVE (baseline missing or environment unstable).
