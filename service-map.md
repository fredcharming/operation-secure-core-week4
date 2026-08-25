# Service Map — 192.168.56.1

Recon performed with:
```
nmap -p 3001,3002,5432,6379,9000 192.168.56.1
```

| Port | State | Service      | Notes |
|------|-------|--------------|-------|
| 3001/tcp | open | nessus (reported) | Actually hosting the lab's OAuth authorization/token endpoints (`/oauth/authorize`, `/oauth/token`) and a protected `/api/profile` endpoint. Service banner is misleading relative to actual function — worth flagging in the writeup as a mislabeled/obscured service. |
| 3002/tcp | open | exlm-agent | Not exercised in this lab session. |
| 5432/tcp | open | postgresql | Likely backing datastore for the OAuth client/user tables. Not directly queried in this exercise. |
| 6379/tcp | open | redis | Possible session/token cache. Not directly queried in this exercise. |
| 9000/tcp | open | cslistener | Not exercised in this lab session. |

## OAuth Endpoints Identified (port 3001)
- `GET /oauth/authorize` — authorization endpoint; observed request included
  `response_type=code`, `client_id=osc-client`, `redirect_uri=http://localhost:8888/callback`,
  `scope=read`, `state=xyz789`.
- `POST /oauth/token` — token endpoint; exchanged an authorization `code` for
  an `access_token` / `refresh_token` pair using `grant_type=authorization_code`.
- `GET /api/profile` — protected resource endpoint; accepted the bearer token
  and returned user profile JSON, including a `role` field.

## Follow-up Items
- Confirm whether ports 3002, 6379, and 5432 expose any auth-adjacent
  functionality (e.g., session storage in Redis, client secrets in Postgres).
- Verify the true identity of the service on 3001 vs. its Nmap-reported
  banner (`nessus`) — banner/service mismatches can indicate a
  deliberately obscured or misconfigured service.
