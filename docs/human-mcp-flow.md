# Cursor (Human-bound programmatic client) using OIDC + MFA

```mermaid
sequenceDiagram
    autonumber
    participant Browser as Human Browser (FE)
    participant CDN as Akamai/Cloudflare (CDN/WAF)
    participant FE as Frontend
    participant BE as Backend (Session Layer)
    participant IdP as Okta / IdP
    participant Gateway as FastAPI MCP Gateway
    participant MCP as MCP Server

    Note over Browser: Human user<br/>No mTLS, only OIDC

    Browser->>CDN: Request FE page (TLS)
    CDN->>FE: Forward request

    FE->>Browser: Check session cookie<br/>If no session → redirect to IdP

    Browser->>IdP: OIDC Authorization Request (PKCE + MFA)
    IdP-->>Browser: Authorization Code

    Browser->>CDN: Send auth code to BE
    CDN->>BE: Forward request

    BE->>IdP: Exchange code for Access Token + Refresh Token
    IdP-->>BE: Tokens

    BE->>Browser: Set HTTP-only session cookie

    Browser->>CDN: Call MCP via BE (session cookie)
    CDN->>BE: Forward request

    BE->>Gateway: Call MCP Gateway with user access token
    Gateway->>Gateway: Validate OIDC access token

    Gateway->>MCP: Invoke MCP tool
    MCP-->>Gateway: Tool result

    Gateway-->>BE: Response
    BE-->>CDN: Response
    CDN-->>Browser: Response
```