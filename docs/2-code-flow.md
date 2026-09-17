# Authorization Code Flow

The Authorization Code flow is considered appropriate when delegated access on behalf of a human user is required and token confidentiality must be preserved. Typical conditions include the following:

- User-centric authorization is required. Access is granted on behalf of an end-user, not merely an application.
- Tokens are issued only through a back-channel exchange with the authorization server.
- Refresh tokens are required

## Proof Key for Code Exchange (PKCE)

Proof Key for Code Exchange (PKCE) is an essential security extension for the OAuth 2.0 authorization code flow, adding a secret handshake to prevent attackers from stealing authorization codes and tokens, especially for public clients (like mobile apps, SPAs) that can't securely store client secrets.

## Zitadel Implementation

### Authorize Request

```sh
curl localhost:13702/aithorize?
```

| Step                          | Description                                              |
| ----------------------------- | -------------------------------------------------------- |
| VerifyAuthRequest()           |                                                          |
| Validate `redirect_uri`       | Must not be empty                                        |
| Validate `prompt` + `max_age` | Must be `none` or `login`, if `login` set `max_age` to 0 |
