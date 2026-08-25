# OAuth Authorization Code Interception Lab — Summary

## Overview
This lab walked through a local OAuth 2.0 authorization-code flow against a test
target (`192.168.56.1`), demonstrating how an intercepted authorization code
and a client-side-trusted user identifier can be abused to escalate access.
All activity was performed against a local/internal lab host, using Kali
tools (`nmap`, Burp Suite Community Edition, `curl`).

## Environment
- **Attacker host:** Kali Linux (`fred@kali`)
- **Target:** `192.168.56.1` (internal lab IP)
- **Proxy/interception tool:** Burp Suite Community Edition v2026.2.3
- **Callback listener:** `localhost:8888/callback`

## Exercise Flow
1. **Recon** — Scanned the target for open services relevant to the OAuth stack.
2. **Traffic interception** — Used Burp Suite's proxy to capture the browser's
   authorization request and the resulting redirect/callback containing the
   authorization `code`.
3. **Code replay** — Manually replayed the captured authorization code against
   the token endpoint to obtain an access token and refresh token.
4. **Privilege check** — Used the stolen access token to call a protected API
   endpoint and confirmed it returned another user's profile data
   (`"role":"admin"`), showing the token was accepted without additional
   binding checks.
5. **Root cause identification** — Located the vulnerable server logic that
   trusts a client-supplied `user_id` field instead of deriving identity from
   verified token claims.

## Files in This Exercise
- `AI_PROMPT_JOURNAL.md` — Record of the AI defensive-mapping prompt used and
  the resulting attack-to-control mapping.
- `service-map.md` — Inventory of services discovered on the target during
  recon, with role/notes for each.
- `README.md` — This file.

## Key Takeaway
Authorization codes and bearer tokens must be treated as bearer secrets:
short-lived, bound to the requesting client (e.g., via PKCE), transmitted only
over TLS, and never trusted as a substitute for server-side identity
verification. Server-side handlers must resolve identity from verified token
claims, not from client-supplied parameters such as `user_id`.
