# Cursor (Human-bound programmatic client) using OIDC + MFA

```mermaid
sequenceDiagram
    autonumber
    participant Cursor
    participant CDN as Akamai/Cloudflare (CDN/WAF)
    participant Gateway as FastAPI MCP Gateway
    participant IdP as Okta / IdP
    participant MCP as MCP Server

    Note over Cursor: Cursor is human-bound<br/>No mTLS, only OIDC

    Cursor->>Gateway: GET /mcp/auth/oidc-config (public)
    Gateway-->>Cursor: OIDC issuer + client_id + redirect_uri

    Cursor->>IdP: OIDC Authorization Request (PKCE + MFA)
    IdP-->>Cursor: Authorization Code

    Cursor->>IdP: Exchange code for Access Token + ID Token
    IdP-->>Cursor: Tokens

    Cursor->>CDN: HTTPS + Access Token (no mTLS)
    CDN->>Gateway: Forward request (TLS only)

    Gateway->>Gateway: Validate OIDC access token<br/>Resolve user identity

    Gateway->>MCP: Invoke MCP tool with user access token
    MCP-->>Gateway: Tool result

    Gateway-->>CDN: Response
    CDN-->>Cursor: Response
```