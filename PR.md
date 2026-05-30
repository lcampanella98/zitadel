# Which Problems Are Solved

- See #9068
- When ZITADEL is configured to use an external OIDC Identity Provider (e.g. Generic OIDC, Google, GitLab), it verifies the signature of the ID token returned by that provider. The verifier was initialised without an explicit algorithm list, causing it to fall back to a [hard-coded set](https://github.com/zitadel/oidc/blob/v3.47.5/pkg/oidc/verifier.go#L211-L221) that excluded valid algorithms such as ES512 (ECDSA using P-521). Any provider that advertised and used an algorithm outside that set would cause login to fail with `signature algorithm not supported`, even when the algorithm was correctly listed in the provider's `/.well-known/openid-configuration` discovery document. 
- Reproduced via the management console login flow using a Generic OIDC provider configured with ES512. The affected code path ([`internal/idp/providers/oidc`](https://github.com/zitadel/zitadel/blob/b2101c2467f9dda122e0b4559f6724fa3e453f1a/internal/idp/providers/oidc/oidc.go)) is shared across all login flows that use [Generic OIDC, GitLab, and Google](https://github.com/zitadel/zitadel/blob/b2101c2467f9dda122e0b4559f6724fa3e453f1a/internal/api/idp/idp.go#L545-L559) identity providers.

The call chain that leads to the error:
1. [`handleCallback`](https://github.com/zitadel/zitadel/blob/b2101c2467f9dda122e0b4559f6724fa3e453f1a/internal/api/idp/idp.go#L396) receives the OAuth callback from the external IdP
2. [`fetchIDPUserFromCode`](https://github.com/zitadel/zitadel/blob/b2101c2467f9dda122e0b4559f6724fa3e453f1a/internal/api/idp/idp.go#L543) creates an OIDC session and calls `FetchUser`
3. [`FetchUser`](https://github.com/zitadel/zitadel/blob/b2101c2467f9dda122e0b4559f6724fa3e453f1a/internal/idp/providers/oidc/session.go#L51) calls [`Session.Authorize`](https://github.com/zitadel/zitadel/blob/b2101c2467f9dda122e0b4559f6724fa3e453f1a/internal/idp/providers/oidc/session.go#L83) which calls [`rp.CodeExchange`](https://github.com/zitadel/oidc/blob/v3.47.5/pkg/client/rp/relying_party.go#L530), which exchanges the auth code for tokens and verifies the id_token signature
4. [`rp.CodeExchange`](https://github.com/zitadel/oidc/blob/v3.47.5/pkg/client/rp/relying_party.go#L530) eventually results in a call to [`CheckSignature`](https://github.com/zitadel/oidc/blob/v3.47.5/pkg/oidc/verifier.go#L176-L187) in the `zitadel/oidc` library, which rejects the token because ES512 is not in the allowed algorithm list, ultimately returning `"signature algorithm not supported"`

# How the Problems Are Solved

- Implemented the [suggestion to globally enable using the signing algorithms from discovery](https://github.com/zitadel/zitadel/issues/9068#issuecomment-2546332018) as follows:
- [`WithSigningAlgsFromDiscovery()`](https://github.com/zitadel/oidc/blob/v3.47.5/pkg/client/rp/relying_party.go#L404) is now enabled by default when constructing the OIDC relying party in [`internal/idp/providers/oidc/oidc.go#L104`](https://github.com/zitadel/zitadel/blob/b2101c2467f9dda122e0b4559f6724fa3e453f1a/internal/idp/providers/oidc/oidc.go#L104). This causes the verifier to read the [`id_token_signing_alg_values_supported`](https://github.com/zitadel/oidc/blob/v3.47.5/pkg/client/rp/relying_party.go#L263-L264) field from the IdP's discovery document at startup and accept exactly the algorithms the provider advertises, rather than a fixed subset.
- This applies to all providers built on the generic OIDC provider:  [Generic OIDC, GitLab, and Google](https://github.com/zitadel/zitadel/blob/b2101c2467f9dda122e0b4559f6724fa3e453f1a/internal/api/idp/idp.go#L545-L559).

> **⚠️ Behaviour change for misconfigured Identity Providers**
>
> Previously, ZITADEL ignored the discovery document's algorithm list and accepted any algorithm in its hard-coded set. A misconfigured IdP that advertised one algorithm but signed tokens with another would have worked silently before and will now be rejected.
>
> Operators using self-hosted or older IdPs with misconfigured discovery documents may encounter login failures after upgrading. The fix is to correct the `id_token_signing_alg_values_supported` field in the IdP's discovery document to match the algorithm it actually uses.
>
> Additionally, if an IdP's discovery document contains an invalid or unrecognised algorithm name (e.g. a typo such as `"RS255"`), ZITADEL will now fail to verify every token from that provider, making the IdP completely unusable. This failure occurs silently at login time rather than at configuration time — there is no upfront validation of algorithm names when the IdP is set up in the console.
> 
> Let me know if these behavior changes are too risky

# Additional Changes

- Adds `TestProvider_New_UsesSigningAlgsFromDiscovery` to verify that the algorithms advertised in the discovery document are correctly reflected in the verifier's accepted algorithm list, including the edge case where the discovery document advertises no algorithms (JOSE library fallback applies).
- Adds a `"successful token exchange with ES512"` test case to `TestSession_FetchUser` that exercises the full token exchange flow with a real ES512-signed JWT, directly reproducing the reported failure scenario.

# Additional Context

- Closes #9068
