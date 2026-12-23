# Public workflow guide
1. Identify task type and recover the actual accepted baseline; do not redo previously completed stages.
2. Clarify objective, boundaries, expected behavior, supported platforms, data, and observable acceptance criteria. Research suitable tools and licenses from authoritative sources.
3. Confirm concept and design; lock requirements and stable identity. Write one self-contained stage specification including baseline/candidate version, allowed edits, dependencies, verification and rollback.
4. Implement only authorized changes in a safe new working version; prioritize reproducibility and preservation of original user data. Use a single implementer; independent reviewer only when justified and available.
5. Run targeted and non-disruptive tests using controlled fixtures. Separate real hardware/GUI verification from synthetic evidence. Mark PASS, FAIL, NOT TESTED, or N/A with reasons.
6. Produce complete versioned SOURCE, RELEASE, DESIGN, REPORTS and DOCS; no duplicate installations or unsupported release claims. Conditional commercial licensing and Store release checks apply only when appropriate.
7. Owner acceptance is a gate, not an implied background decision. Never publish, install, delete or migrate without the proper scope and authorization. Archive only proven stale items with full rollback manifest after acceptance.
8. Optional EGM reviews are risk-based. Nothing in this plugin grants access, bypasses a host safeguard, or guarantees testing capability.

