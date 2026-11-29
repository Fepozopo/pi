# Web security in Go

Apply these Go-specific practices alongside the general controls in `controls.md`. Inspect the existing application and its dependencies before changing it.

- Render untrusted values with `html/template` contextual escaping; do not convert them to trusted types such as `template.HTML`, `template.URL`, or `template.JS`. Test rendered output in its actual HTML, URL, or JavaScript context.
- Bind untrusted SQL values using parameterized queries through `database/sql` or existing generated queries such as sqlc. Map dynamic identifiers to a fixed allowlist; placeholders do not bind identifiers.
- Use `crypto/rand` for session IDs, API keys, reset tokens, CSRF tokens, and CSP nonces. Compare secret tokens or MACs using appropriate constant-time APIs. Use `hmac.Equal` for MACs.
- Configure `http.Server` timeouts for request headers, reads, writes, and idle connections as appropriate. Propagate request contexts and operation deadlines to database and network calls; a deadline does not stop work that ignores its context.
- Bound request bodies with `http.MaxBytesReader` where appropriate and enforce separate per-file and expanded-archive limits. For archives, reject escaping paths and symlinks, validate all entries before writing, and use filesystem APIs that constrain traversal where available.
- Avoid `exec.CommandContext` with a shell and untrusted command text. Pass fixed executable and arguments separately, then validate arguments against their intended grammar; argument separation alone does not prevent option injection.
- For server-side HTTP requests, parse URLs, validate allowed destinations, and configure redirect, proxy, timeout, and response-size policies. If allowing arbitrary public hosts, ensure actual connections use validated addresses rather than relying on a separate DNS check.
- Review `go.mod`, `go.sum`, and dependency overrides. Use `go mod verify`, `go mod tidy -diff`, and `govulncheck` as complementary checks, not proof of safety. Run relevant tests and `go vet`.
- Exercise security boundaries through `net/http/httptest` where practical. Assert status, response content, persisted state, and absence of unauthorized side effects; include cross-user and malformed-input cases.
