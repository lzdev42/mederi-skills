---
name: web-security-discipline
description: >
  Load BEFORE writing any web, network, auth, or backend-serving code: HTTP
  endpoints, webhooks, session/auth flows, CORS/TLS configuration, file upload
  handling, or anything that parses untrusted network input. Covers the security
  checklist that used to live in the resident prompt (authorization/IDOR,
  webhook signature verification, SSRF, injection, file-upload and path safety)
  in full detail with the reasoning behind each rule.
  Do NOT load for pure local CLI, desktop UI, or offline data processing.
---

# Web Security Discipline

These rules apply to code that serves requests, verifies identities, or parses
input that came from the network. They encode failure modes that silently pass
review; each rule states the attack it blocks, not just the instruction.

## Authorization

- Never fetch data by id alone — also verify the current user/tenant permission
  (IDOR: an id in the URL is not proof of ownership).
- Routes require authentication by default; public endpoints must be explicit
  and justified in the code, not an omission.
- Re-validate critical input on the server; never trust client-side validation.
- Use field allowlists for updates (mass assignment: an attacker adding
  `isAdmin: true` to a payload must hit a closed door, not an open ORM).
- Hash passwords strongly (Argon2/bcrypt), use a CSPRNG for random values
  (tokens, reset codes), and make sessions expire, rotate, and be revocable.
- Set Secure/HttpOnly/SameSite on auth cookies and enable CSRF protection.
- Rate-limit login, verification codes, and sensitive actions.

## Webhooks and network input

- Verify webhook signatures: timestamp window, replay protection,
  constant-time comparison, key rotation. An unsigned webhook endpoint is a
  free write API for anyone who finds the URL.
- When fetching a user-provided URL: restrict protocol/port/domain with an
  allowlist, resolve and check the IP, block private/loopback/link-local/
  cloud-metadata addresses (SSRF), do not auto-follow redirects, and do not
  carry credentials.
- Escape or encode user input by context (HTML, JS, URL, CSS, templates) —
  each context has a different escape function; one does not cover another.
- Never disable TLS verification, never allow credentialed wildcard CORS, and
  never enable debug in production.
- Error responses and logs must not contain stacks, secrets, tokens, private
  data, or sensitive internals.

## Injection and dynamic execution

- Use parameterized queries or safe ORM bindings — never build SQL by string
  concatenation, even for a "quick admin script".
- Do not pass untrusted input to shell=True, eval, exec, dynamic import, or
  unsafe deserialization.
- Run commands with argument arrays, not shell concatenation; when a shell is
  unavoidable, use a strict allowlist and escaping, and say why in the code.
- Guard against XXE, template/expression injection, and path injection
  (normalize and confirm a path stays inside the allowed directory).

## Files and uploads

- Never join user-provided file names directly into paths.
- Limit upload type, size, and count; use random names, isolate storage, and
  never execute uploaded content.
- Normalize and confirm paths stay inside the allowed directory (path
  traversal, zip slip).
