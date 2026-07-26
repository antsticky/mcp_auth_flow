# Authentication Flow

## Table of Content
- [Summary](#summary) 
- [User Flows](#user-flows)
   - [M2M (Machine-to-Machine) with mTLS + client_credentials](#m2m-machine-to-machine-with-mtls--client_credentials)
   - [Cursor (Human-bound programmatic client) using OIDC + MFA](#cursor-human-bound-programmatic-client-using-oidc--mfa)
   - [Human FE + BE using OIDC + MFA](#human-fe--be-using-oidc--mfa)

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
| [Cursor](docs/cursor-mcp-flow.md) | MCP Proxy (Agent + Human) | TLS only | Validates OIDC |
| [Human FE+BE](docs/human-mcp-flow.md) | Human | TLS only | Validates OIDC + session |

This architecture requires exposing several endpoints on the Frontend and MCP Gateway, but never the MCP Server:

- Frontend:
   - `/login` route: redirects the user to the IdP for OIDC login
   - protected routes: accessible only when a valid `session is` present
- MCP Gateway
   - `/m2m/mcp` (mLTS proteceted): CDN validates mTLS, strips all client‑certificate headers, and injects trusted metadata; OAuth2 client_credentials tokens are accepted which is validated on the MCP gateway.
   - `/mcp` (no mTLS required): CDN performs basic traffic filtering (e.g., DDoS); only OIDC access tokens are accepted
   - `/auth/{company_id}/providers` (no mTLS requires); CDN only filters traffic; tenant routing is determined by caller domain, and the MCP Gateway validates that the caller domain matches the requested company_id. Example:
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

## Session Management
The MCP Gateway creates a crucial role in the session management in the case of the Cursor and Human based authentication flow. Session management in MCP is built around a single session_id that ties together the user’s authentication lifecycle, token storage, and token refresh logic. The MCP Gateway and the client (React FE or Cursor) both rely on this shared session identifier to coordinate secure access.

### Redis‑backed session storage
Redis stores all session‑related data keyed by the session_id, including:
- **access_token**: short‑lived credential used for calling /mcp
- **refresh_token**: long‑lived credential used only by the MCP Gateway
- **expiry metadata**: access token expiry, refresh token expiry, and session lifetime

This ensures that token lifecycle is centrally managed and that no sensitive long‑lived credentials ever reside on the frontend or in Cursor.

### MCP Gateway token lifecycle
The MCP Gateway can generate and validate access tokens for any active session_id. When a client calls /auth/{session_id}/refresh, the gateway:
- validates the refresh token stored in Redis
- rotates the refresh token
- issues a new access token
- updates the session record

If the refresh token is expired or revoked, the gateway rejects the refresh request and the client must restart the login flow.

### Updated Access Token Validation (with `kid` + JWKS)
Every call to the /mcp endpoint includes:

```json
Authorization: Bearer <access_token>
```

The MCP Gateway validates the access token by checking:
- JWT header — extracting kid and selecting the correct public key from the IdP’s JWKS (fetch from IdP only if outdated)
- signature — verifying the JWT signature using the selected JWKS key (offline, using cached JWKS; fetch only if cache is outdated)
- issuer — ensuring the token was issued by the configured IdP
- audience — confirming the token is intended for MCP
- expiry — rejecting expired tokens
- session binding — ensuring the token belongs to the correct session_id

This is the standard, correct OIDC validation flow.

## User Flows

### M2M (Machine-to-Machine) with mTLS + client_credentials
In M2M communication the flow is fully automated and never involves human interaction. The client machine first obtains an access token from the IdP using its `client_id` and `client_secret`. It then sends the access token together with its mTLS client certificate to the CDN. The CDN performs the mTLS handshake, validates the certificate, strips any incoming client‑certificate headers, and injects trusted metadata indicating that mTLS validation succeeded. The request is then forwarded to the MCP Gateway’s `/m2m/mcp` endpoint, where the gateway validates both the trusted mTLS metadata and the OAuth2 client_credentials token. The injected metadata looks like:

```json
X-Client-Cert-Valid: true
X-Client-Cert-Subject: CN=machine123
X-Client-Cert-Issuer: CN=YourCA
X-Client-Cert-Fingerprint: <sha256>
```

See the flow in more detail here: [M2M Auth Flow](docs/m2m-mcp-flow.md)

### Cursor (Human-bound programmatic client) using OIDC + MFA
Cursor is a desktop agent that authenticates on behalf of a human user. When the user initiates login, Cursor requests the OIDC provider configuration (`issuer`, `client_id`, `redirect_uri`, `scopes`) from the `/auth/{company_id}/providers` endpoint. As part of this step, the MCP Gateway creates a new `session_id`, which Cursor stores and uses throughout the authentication lifecycle.

The user signs in at the IdP and completes MFA in the browser. After successful authentication, the IdP returns an authorization code to Cursor’s local MCP proxy callback endpoint. The MCP proxy exchanges this `authorization code` at the MCP Gateway’s `/auth/{session_id}/auth_token` endpoint, where the gateway validates the `authorization code`, `client_id`, `issuer`, `redirect_uri`, and the PKCE verifier.

After the authorization‑code exchange, the MCP Gateway returns a short‑lived `access_token` and stores a `refresh_token` inside the session. Cursor uses the access_token to call the `/mcp` endpoint; if the token is expired or invalid, the MCP proxy attempts to obtain a new one from the MCP Gateway using the stored session_id. If the gateway cannot refresh the token (for example, if the refresh token has expired or been revoked), Cursor prompts the user to reconnect and restart the login flow.

In this flow, Cursor effectively behaves like a frontend client, with the nuance that the `/login` redirect configuration is provided dynamically through the `/providers` endpoint.

See the flow in more detail here: [Cursor Auth Flow](docs/cursor-mcp-flow.md)

### Human FE + BE using OIDC + MFA
In the human‑driven flow, the user interacts with the frontend application, which initiates authentication through OIDC with PKCE. When the user clicks “Sign in,” the FE requests the OIDC provider configuration (`issuer`, `client_id`, `redirect_uri`, `scopes`) from the `/auth/{company_id}/providers` endpoint. During this step, the MCP Gateway creates a new session_id and returns it to the FE backend, which stores it in an **HTTP‑only cookie** to ensure it cannot be accessed or manipulated by client‑side scripts.

The FE then redirects the user’s browser to the IdP’s authorization endpoint using the PKCE challenge and the configured redirect URI. The user signs in at the IdP and completes MFA. After successful authentication, the IdP returns an authorization code to the FE’s backend callback endpoint.

The backend exchanges this authorization code at the MCP Gateway’s `/auth/{session_id}/auth_token endpoint`, where the gateway validates the `authorization code`, `client_id`, `issuer`, `redirect_uri`, and the PKCE verifier. Once validated, the MCP Gateway returns a short‑lived access_token and stores a `refresh_token` inside the session record in Redis.

The FE uses the access_token to call the MCP Gateway’s `/mcp` endpoint on behalf of the user. When the access token expires, the FE backend attempts to refresh it by calling `/auth/{session_id}/refresh`. If the refresh token is invalid, expired, or revoked, the backend instructs the FE to restart the login flow, prompting the user to authenticate again.

This flow mirrors the Cursor flow, but with the browser‑based FE acting as the OIDC client and the backend handling the authorization‑code exchange and token lifecycle.

See the flow in more detail here: [Human Auth Flow](docs/human-mcp-flow.md)