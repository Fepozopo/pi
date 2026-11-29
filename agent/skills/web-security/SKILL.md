---
name: web-security
description: Review, design, implement, or test security controls in web applications. Use for threat modeling, authentication, authorization, injection, browser security, data exposure, SSRF, secrets, abuse prevention, and incident response across web technology stacks.
---

# Web security

Use this skill for defensive work on web services. Identify assets, entry points, trust boundaries, attacker capabilities, and impact before proposing controls. Use OWASP Top 10 and STRIDE to organize the review; prioritize concrete exploitable paths over checklist compliance. Apply controls at server-side boundaries and test both authorized behavior and malicious inputs.

Read `references/controls.md` for practical controls. Apply them to the application's architecture and threat model rather than treating them as a universal checklist. Consult current authoritative guidance when a decision depends on evolving standards or provider behavior. For Go services, also read `references/go.md`.

## Workflow

1. Inspect relevant routes, data flows, dependencies, deployment boundaries, and existing safeguards. Trace untrusted input to security-sensitive operations.
2. Describe the attack and required security invariant. Distinguish authentication from authorization and identify the principal and resource involved.
3. Prefer established platform and project facilities. Make the smallest change that enforces the invariant at the authoritative boundary while preserving legitimate use cases.
4. Test observable outcomes for allowed, denied, missing, malformed, cross-user, and boundary inputs as applicable. Exercise the full request path where feasible; verify rejected requests do not leak sensitive data or change state.
5. Report findings with evidence, impact, changes, tests, and residual risks. Do not claim a security audit is exhaustive without coverage.
