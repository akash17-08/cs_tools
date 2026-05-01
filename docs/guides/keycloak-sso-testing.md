---
title: Testing Keycloak SSO with ThoughtSpot
---

# Testing Keycloak SSO with ThoughtSpot

This guide walks you through testing __Keycloak__ SSO (Single Sign-On) with your __ThoughtSpot__ cluster using __CS Tools__. Since you may not have access to a live Keycloak-enabled environment immediately, this guide covers both the pre-access preparation you can do now and the full testing steps once access is granted.

---

## How It Works

Keycloak acts as an identity provider (IdP). When ThoughtSpot is configured to trust Keycloak (via SAML or OIDC), users authenticate through Keycloak and receive a token — specifically a **JWT bearer token** — that ThoughtSpot honors.

CS Tools already supports bearer token authentication (`bearer_token` field in your config). This means once you have a Keycloak-issued token for a ThoughtSpot admin user, you can plug it straight into CS Tools without any code changes.

```
Keycloak  ──(issues JWT)──▶  CS Tools  ──(Bearer Token)──▶  ThoughtSpot REST API
```

---

## Prerequisites

Before you can run the tests you need:

- [ ] A __ThoughtSpot__ cluster (Software 9.x+ or Cloud) with Keycloak SSO enabled
- [ ] A Keycloak realm configured as a SAML or OIDC IdP in ThoughtSpot
- [ ] A Keycloak service account (or personal account) mapped to a ThoughtSpot **admin** user
- [ ] The Keycloak token endpoint URL and client credentials
- [ ] CS Tools installed ([Getting Started](../getting-started.md))

!!! info "Don't have access yet?"
    You can complete **Steps 1 and 2** below without a live Keycloak environment. Save the config file and token-fetch script now so you're ready the moment access is granted.

---

## Step 1 — Prepare Your CS Tools Config

Create a CS Tools config that uses `bearer_token` authentication. You will fill the token value in Step 3.

```bash
cs_tools config create \
  --config keycloak-test \
  --url    https://your-thoughtspot.example.com \
  --username your-admin@example.com
```

When prompted for a password or secret key, you can enter a placeholder — you will override it with `bearer_token` in the next step.

Alternatively, export environment variables (useful for CI or scripted testing):

```bash
export CS_TOOLS_THOUGHTSPOT__URL="https://your-thoughtspot.example.com"
export CS_TOOLS_THOUGHTSPOT__USERNAME="your-admin@example.com"
export CS_TOOLS_THOUGHTSPOT__BEARER_TOKEN="<token-goes-here>"
```

---

## Step 2 — Write a Token-Fetch Script

Save the following script so you can quickly retrieve a fresh token from Keycloak. Tokens are short-lived (default 5 minutes in most Keycloak configurations), so you'll run this before each CS Tools session.

=== ":simple-python: Python"

    ```python
    # fetch_keycloak_token.py
    import os
    import requests

    KEYCLOAK_URL    = os.environ["KEYCLOAK_URL"]          # e.g. https://keycloak.example.com
    REALM           = os.environ["KEYCLOAK_REALM"]        # e.g. thoughtspot
    CLIENT_ID       = os.environ["KEYCLOAK_CLIENT_ID"]
    CLIENT_SECRET   = os.environ["KEYCLOAK_CLIENT_SECRET"]
    USERNAME        = os.environ["KEYCLOAK_USERNAME"]
    PASSWORD        = os.environ["KEYCLOAK_PASSWORD"]

    token_url = f"{KEYCLOAK_URL}/realms/{REALM}/protocol/openid-connect/token"

    resp = requests.post(token_url, data={
        "grant_type":    "password",
        "client_id":     CLIENT_ID,
        "client_secret": CLIENT_SECRET,
        "username":      USERNAME,
        "password":      PASSWORD,
    })
    resp.raise_for_status()

    access_token = resp.json()["access_token"]
    print(access_token)
    ```

    Run it and capture the token:

    ```bash
    TOKEN=$(python fetch_keycloak_token.py)
    export CS_TOOLS_THOUGHTSPOT__BEARER_TOKEN="$TOKEN"
    ```

=== ":simple-curl: curl"

    ```bash
    TOKEN=$(curl -s -X POST \
      "${KEYCLOAK_URL}/realms/${KEYCLOAK_REALM}/protocol/openid-connect/token" \
      -d "grant_type=password" \
      -d "client_id=${KEYCLOAK_CLIENT_ID}" \
      -d "client_secret=${KEYCLOAK_CLIENT_SECRET}" \
      -d "username=${KEYCLOAK_USERNAME}" \
      -d "password=${KEYCLOAK_PASSWORD}" \
      | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

    export CS_TOOLS_THOUGHTSPOT__BEARER_TOKEN="$TOKEN"
    ```

---

## Step 3 — Verify the Connection

Once you have a live token, validate the connection with CS Tools:

```bash
cs_tools config check --config ENV:
```

A successful response looks like:

```
✔  Connected to ThoughtSpot  (v10.x.x)
✔  Authenticated as           your-admin@example.com  [BEARER_TOKEN]
✔  Admin privileges           yes
```

If you see `HTTP 401`, your token has expired — re-run the token-fetch script and try again.

---

## Step 4 — Run Functional Tests

With the connection verified, run a few lightweight CS Tools commands to confirm Keycloak SSO end-to-end:

### 4a. List users (confirms session + admin scope)

```bash
cs_tools tools user-management sync --help   # dry-run, no data needed
```

### 4b. Fetch system info

```bash
cs_tools config check --config ENV:
```

### 4c. Run a read-only searchable metadata pull

```bash
cs_tools tools searchable metadata \
  --syncer "csv://directory=./test-output" \
  --config ENV:
```

Check `./test-output/` for CSV files — if they're populated, the full API surface is working under the Keycloak-authenticated session.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `HTTP 401 Unauthorized` | Token expired | Re-fetch token (tokens typically last 5 min) |
| `HTTP 403 Forbidden` | User not mapped as ThoughtSpot admin | Check ThoughtSpot group mappings in Keycloak |
| `Cannot connect` | Cluster unreachable | Check VPN / network access |
| `CERTIFICATE_VERIFY_FAILED` | SSL cert issue | Add `--disable-ssl` to config or fix cert |
| Token fetch fails | Wrong client credentials or realm | Confirm `KEYCLOAK_REALM` and client secret |

---

## Automating Token Refresh

For long-running scripts or CI jobs, wrap your CS Tools invocation in a small shell function that refreshes the token before each run:

```bash
run_with_fresh_token() {
  export CS_TOOLS_THOUGHTSPOT__BEARER_TOKEN=$(python fetch_keycloak_token.py)
  "$@"
}

run_with_fresh_token cs_tools tools searchable metadata \
  --syncer "csv://directory=./output" \
  --config ENV:
```

---

## Related Resources

- [Getting Started with CS Tools](../getting-started.md) — install and configure
- [ThoughtSpot Bearer Token Auth](https://developers.thoughtspot.com/docs/api-authv2#bearerToken)
- [ThoughtSpot SAML SSO Setup](https://docs.thoughtspot.com/cloud/latest/saml-sso)
- [Keycloak Getting Started](https://www.keycloak.org/getting-started)
