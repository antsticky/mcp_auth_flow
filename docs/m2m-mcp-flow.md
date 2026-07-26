# M2M (Machine-to-Machine) with mTLS + client_credentials

```mermaid
sequenceDiagram
    autonumber
    participant Machine
    participant CDN as Akamai/Cloudflare (CDN/WAF)
    participant Gateway as FastAPI MCP Gateway
    participant IdP as Okta / IdP
    participant MCP as MCP Server

    Note over Machine: Machine has client cert + client_credentials<br/>No human involved

    Machine->>IdP: Request access token (OAuth2 client_credentials)
    IdP-->>Machine: Access token (machine identity)

    Machine->>CDN: HTTPS + mTLS + Access Token
    CDN->>CDN: Validate client certificate (mTLS)
    CDN->>Gateway: Forward request + trusted mTLS metadata

    Gateway->>Gateway: Check mTLS metadata<br/>Check token type = client_credentials

    Gateway->>MCP: Invoke MCP tool<br/>Attach machine access token
    MCP-->>Gateway: Tool result

    Gateway-->>CDN: Response
    CDN-->>Machine: Response
```