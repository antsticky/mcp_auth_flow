# Authentication Flow

## Summary
Our aim is to operate a secure MCP server that can be accessed by three distinct identities:
- human users,
- machine‑to‑machine (M2M) clients,
- and desktop agents such as Cursor.

Each use‑case requires a different authentication flow to preserve user experience while maintaining strong security guarantees.

The recommended security layers include: a CDN (Akamai or Cloudflare), an MCP Gateway, and the MCP Server. Their responsibilities are summarized below:

| Flow | Identity | CDN Behavior | Gateway Behavior |
|------|----------|--------------|------------------|
| [M2M](docs/m2m-mcp-flow.md) | Machine | Requires mTLS | Validates mTLS + OAuth2 client_credentials |
| [Cursor](docs/cursor-mcp-flow.md) | Agent + Human | TLS only | Validates OIDC |
| [Human FE+BE](docs/human-mcp-flow.md) | Human | TLS only | Validates OIDC + session |

This architecture requires exposing several endpoints on the Frontend and MCP Gateway, but never the MCP Server:

- Frontend:
   - `/login` route: redirects the user to the IdP for OIDC login
   - protected routes: accessible only when a valid session is present
- MCP Gateway
   - `/m2m/mcp` (mLTS proteceted): CDN validates mTLS, strips incoming client‑cert headers, and injects trusted metadata; OAuth2 client_credentials tokens are accepted which is validated on the MCP gateway.
   - `/mcp` (no mTLS required): CDN performs basic traffic filtering (e.g., DDoS); only OIDC access tokens are accepted
   - `/auth/{company_id}/providers` (not mTLS requires); CDN only filters traffic; tenant routing is determined by caller domain, and the MCP Gateway validates that the caller domain matches the requested company_id. Example:
   ```json
   {
      "providers": [
         {
            "name": "okta-eu",
            "issuer": "https://eu.okta.com/oauth2/default",
            "client_id": "cursor-client-eu",
            "redirect_uri": "https://app.company.com/auth/callback/eu",
            "scopes": ["openid", "profile", "email"]
         },
         {
            "name": "okta-us",
            "issuer": "https://us.okta.com/oauth2/default",
            "client_id": "cursor-client-us",
            "redirect_uri": "https://app.company.com/auth/callback/us",
            "scopes": ["openid", "profile", "email"]
         },
         {
            "name": "azure-ad",
            "issuer": "https://login.microsoftonline.com/tenant/v2.0",
            "client_id": "cursor-client-azure",
            "redirect_uri": "https://app.company.com/auth/callback/azure",
            "scopes": ["openid", "profile", "email"]
         }
      ]
      }
   ```
   - `/auth/{session_id}/auth_token` (no mTLS required): CDN only filters traffic; the MCP Gateway validates the authorization code, client_id, issuer, and PKCE verifier

OAuth2 client_credentials and OIDC tokens represent two different authentication models (assets). OAuth2 client_credentials use a client_id and client_secret, while OIDC requires human authentication (username/password + MFA).


## User Flows

### M2M (Machine-to-Machine) with mTLS + client_credentials

[M2M Auth Flow](docs/m2m-mcp-flow.md)

### Cursor (Human-bound programmatic client) using OIDC + MFA

[Cursor Auth Flow](docs/cursor-mcp-flow.md)

### Human FE + BE using OIDC + MFA

[Human Auth Flow](docs/human-mcp-flow.md)