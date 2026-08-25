# AI Prompt Journal — Defensive Mapping (10 min)

## Prompt Used
> "role":"admin" and note the code line. What defensive control would have
> prevented each attack I ran today? Map each attack to one OWASP control.

## Vulnerable Code Identified
Location: `/validate` endpoint (server-side)
```js
const requestedId = req.body.user_id; // ← trusts client input
// Should have used verified token claims instead
```
The handler derives the acting user's identity from a client-supplied
`user_id` field rather than from the verified claims inside the access
token. This allowed the returned profile to reflect `"role":"admin"` for a
request whose token was not scoped to an admin account, since the server
never cross-checked the token's subject against the requested ID.

## Attack → Control Mapping

| # | Attack Step | Root Cause | OWASP Mapping | Preventive Control |
|---|-------------|------------|----------------|---------------------|
| 1 | Code interception via Burp proxy | Authorization code and callback traffic observable in-transit | OWASP A02 — Cryptographic Failures / Transport Layer Protection | Enforce HTTPS/TLS on all OAuth endpoints and redirect URIs; HSTS; reject plaintext HTTP callbacks. |
| 2 | Code replay against `/oauth/token` | No client-binding or single-use enforcement on the authorization code | OWASP A07 — Identification and Authentication Failures | Implement PKCE (code_verifier/code_challenge), bind the code to the originating client session, enforce short code expiry and one-time use. |
| 3 | Privilege escalation via `/validate` (trusting `user_id` from request body) | Server trusts client-supplied identity instead of verified token claims | OWASP A01 — Broken Access Control (also overlaps A07) | Resolve identity strictly from the verified access token's claims (e.g., `sub`/subject) server-side; never accept an identity parameter from the client for authorization decisions. |

## Verification Notes
- Confirmed the `/api/profile` response returned `"role":"admin"` for the
  attacker-held token, corroborating the access-control failure rather than
  a token-forgery issue — the token was validly issued, but the
  authorization logic downstream (`/validate`) did not enforce
  claim-based identity checks.
- Confirmed the interception was possible only because traffic was proxied
  through an inspectable local proxy (Burp) over `http://` in the lab
  environment; a production deployment must terminate this exposure via TLS.
- No unauthorized production system was accessed; all steps were performed
  against the local lab target (`192.168.56.1`) and loopback callback
  listener (`localhost:8888`).
