# Web security controls

Apply these controls according to the application's architecture and threat model.

## Authentication and sessions

- Define a consistent canonical account identifier for creation, lookup, and update. Email normalization is a product decision: local-part case sensitivity cannot universally be assumed.
- Treat session cookies as bearer credentials. Set `HttpOnly`, `Secure`, and an appropriate explicit `SameSite`; minimize domain, path, and lifetime, and clear cookies with matching scope. SameSite is defense in depth, not a general replacement for CSRF protection.
- Enforce expiration and revocation server-side on each session lookup; clearing a browser cookie alone does not revoke a stolen session. Consider inactivity and absolute limits. Stateless bearer credentials make individual revocation harder unless combined with server-side state. Require fresh authentication or step-up for sensitive changes.
- Make reset tokens unpredictable, account-bound, short-lived, single-use, and stored hashed. Invalidate existing sessions after reset and notify the user. Return the same public status and message for known and unknown accounts; avoid leaking links in responses or logs. Consider asynchronous processing to reduce timing differences.
- Use an established password KDF such as Argon2id with unique salts, stored algorithm parameters, and a benchmarked cost appropriate to the service. After successful verification, upgrade obsolete hashes. Guard expensive authentication work against resource exhaustion.
- Rate-limit before expensive work using both trusted-proxy-aware source identity and normalized account identity; handle known and unknown accounts consistently. In distributed deployments use a shared limiter or edge service rather than assuming in-process counters are global.
- OAuth delegates authorization; an access token is not automatically an identity assertion. For OIDC, use a mature library and validate signature, issuer, audience, expiry, and nonce where required; bind the transaction with state and PKCE. Request minimal scopes.
- Generate API keys with a cryptographically secure random generator, hash high-entropy keys when verification is all that's needed, limit scope, transmit securely, and support revocation. Check scopes after authentication.
- Favor phishing-resistant WebAuthn where appropriate. TOTP uses a shared secret and can be phished; rate-limit attempts and atomically prevent reuse of an accepted time step. Protect TOTP secrets and atomically consume one-time recovery codes. Evaluate the weakest enabled fallback and make recovery auditable, risk-appropriate, and user-notified.

## Authorization

- Deny by default and apply least privilege. Authenticate the caller and authorize every access to a resource on the server. Combine role-based policies for stable responsibilities with attribute- or ownership-based decisions for resource-specific access.
- Never treat a client-provided identifier, hidden UI, or hard-to-guess identifier as authorization. Scope database lookups by owner or tenant where possible. Return an appropriately non-disclosing response for missing and unauthorized objects. Test cross-user access, not just anonymous access. Derive prices and discounts from trusted server data, not hidden form fields.
- Authorize before streaming protected files and resolve storage paths from trusted metadata. A signed URL is a short-lived bearer credential: authorize issuance, bind the signature to the resource, action, and expiry, compare MACs safely, and avoid leaking URLs through logs or referrers.

## Untrusted input and execution

- Validate input against an explicit allowed grammar and reject invalid values rather than silently changing them. Sanitization implements a content policy and does not replace encoding at the output context.
- Parameterize untrusted SQL values. Use existing generated queries where appropriate; do not concatenate data into SQL. Parameters cannot substitute SQL identifiers, so map dynamic identifiers to a fixed allowlist.
- When invoking external commands, avoid shell interpretation, use fixed executable and argument boundaries, and validate arguments because options can still be dangerous.
- Bound upload and expanded sizes, validate actual bytes with format-appropriate checks, use server-generated names, and store outside public static directories. A magic-byte check alone cannot prove a file is safe to parse or serve.
- For archive extraction, validate all entries before writing: reject absolute and escaping paths, unsafe platform-specific separators, and symlinks; check containment with platform-aware relative paths. Avoid following pre-existing links or racing filesystem changes; use filesystem APIs that constrain traversal where available. Cap entries and actual expanded bytes to limit archive bombs.
- Treat retrieved text, user messages, and model output as untrusted. Separate trusted instructions and user content into provider-supported roles, but do not rely on prompt separation as a security boundary. Give LLM tools only required capabilities and bind user identity and authorization in deterministic server code, not model-supplied parameters.

## Browser and response boundaries

- Render untrusted values using contextual escaping appropriate to the output location. Do not mark untrusted values as trusted markup or script. In the DOM use `textContent` for text; only render sanitized HTML when a feature requires it. Test reflected, stored, and DOM-based paths as relevant.
- Protect cookie-authenticated state-changing requests with an appropriate CSRF defense. For server-side sessions, generate an unpredictable per-session token using a cryptographically secure random generator, include it in protected forms, and reject missing or mismatched tokens before mutation. Compare tokens safely. XSS can defeat CSRF tokens, so prevent both.
- Use exact trusted-origin checks for browser mutations where appropriate; if `Origin` is absent, validate the parsed `Referer` origin, with an explicit fail-closed policy. Same-site is not the same as same-origin; sibling domains can be same-site. Non-browser clients and webhooks may need separate authenticated routes.
- Scope CORS to routes and origins that require it. Do not reflect arbitrary origins while allowing credentials. A public credential-free endpoint can allow `*`; private endpoints should only grant explicitly required origins, methods, and headers. CORS is not authorization or a complete CSRF defense.
- Use a restrictive CSP as defense in depth. Prefer external scripts; for necessary inline scripts use a fresh unpredictable response nonce, never a client-supplied or fixed value. Control framing with `frame-ancestors`, and sandbox embedded content with only required capabilities; combining `allow-scripts` and `allow-same-origin` is unsafe for same-origin untrusted frames. Test application compatibility.
- Set appropriate `X-Content-Type-Options`, framing and referrer policies, and other isolation headers based on actual resource needs. Do not deploy HSTS or `includeSubDomains` without confirming HTTPS coverage.
- Use explicit response types to prevent stored internal fields from leaking to public APIs. Return generic 5xx messages while recording safe diagnostics server-side. Panic recovery is a last resort, not a substitute for expected-error handling, and cannot reliably replace a response already sent.
- Restrict post-login redirects to an explicit allowlist of intended destinations; a leading slash alone doesn't reject `//host`.

## Outbound requests, infrastructure, and storage

- Avoid arbitrary outbound destinations where possible; accept an identifier and construct the destination, or allowlist exact HTTPS hosts after parsing. Account for redirects, proxy configuration, timeouts, and response-size limits. If arbitrary public destinations are essential, validate every resolved IPv4/IPv6 address and ensure the actual connection uses a validated address; a separate DNS check alone does not prevent rebinding.
- Load required secrets from a protected runtime source and fail startup if essential values are absent. Keep credentials and signing keys out of source, images, logs, and unnecessary build artifacts. Treat a committed real secret as compromised: revoke or rotate it and investigate exposure, not merely delete the line.
- Limit build context with `.dockerignore`, copy only runtime artifacts in multi-stage images, and run with appropriate unprivileged permissions. Serve only curated public directories.
- Review direct and transitive dependencies and dependency overrides. Run integrity, dependency hygiene, vulnerability, and test checks in CI with minimally privileged, pinned actions; clean reports do not prove the software is safe.
- Use TLS with certificate and hostname verification. If TLS terminates at a proxy, prevent public bypass, secure the proxy-to-app hop as required, and trust forwarded headers only from the actual configured proxy chain. Automate certificate renewal.
- Minimize stored sensitive data. Where reversible protection is required, use authenticated encryption with a unique nonce per key, keep keys separate, version ciphertext, and plan rotation, backup, migration, and retirement. Re-encryption after compromise cannot protect copies already stolen with the old key. Encrypt sensitive files before writing and decrypt only after authorization.
- Keep database access and credentials least-privileged; SQLite relies primarily on filesystem permissions. Encrypt backups and untrusted network connections. Avoid handling card data where a hosted provider can do so; authenticate webhook messages, validate operation identifiers, and enforce payment state transitions.

## Availability and incident response

- Combine per-client rate limits, shared concurrency/throttle limits, bounded work queues, body and result limits, operation deadlines, and server connection timeouts. Ensure quota checks and consumption are atomic. Deadlines and cancellation only work if downstream operations honor them. Account for multi-instance coordination.
- App-level load shedding reduces overload but cannot stop a volumetric flood that saturates the network; use upstream DDoS filtering where needed. Bot signals are noisy; challenge or block proportionately. Verify CAPTCHA results server-side, and don't mistake CAPTCHA for DDoS mitigation.
- Log correlated security events with useful outcomes and identifiers without passwords, session identifiers, reset links, tokens, or unnecessary sensitive data. Central redaction is a backstop; check nested fields and alternate names. Monitor aggregated signals, attach actionable runbooks to alerts, and publish a maintained disclosure contact, for example RFC 9116 `security.txt`.
- For a suspected incident, assess blast radius, impact, and whether exploitation is active; assign a clear coordinator and communicate status. Contain further harm, preserve evidence before destructive cleanup, recover without reintroducing the weakness, and report confirmed facts and uncertainties. Follow with a blameless postmortem and owned corrective actions; involve legal or compliance for notification duties.
