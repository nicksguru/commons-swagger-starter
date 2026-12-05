# CommonsSwaggerAutoConfiguration

`guru.nicks.commons.swagger.config.CommonsSwaggerAutoConfiguration` — module `swagger-starter`.

OpenAPI v3 auto-configuration for springdoc. Active when `springdoc.api-docs.enabled=true`; it decorates the Swagger page with security schemes and API metadata — reach for it when you want Swagger UI to offer authentication and a proper API title without writing any OpenAPI config code.

## Overview

- Registers an `OpenAPI` bean (only if none exists yet — `@ConditionalOnMissingBean`) built from [SwaggerProperties](../domain/SwaggerProperties.md) bound to the `swagger.*` properties.
- Registers four security schemes (see constants below); controllers opt into them via [OpenApiAuth](../OpenApiAuth.md) or explicit `@SecurityRequirement` annotations.
- Hides security principals from controller signatures in the docs: `AuthenticatedPrincipal`, `Principal` arguments and `@AuthenticationPrincipal`-annotated parameters are excluded via `SpringDocUtils.getConfig()`.
- Adds a relative `Server` entry (`url = "/"`) so Swagger UI detects the HTTPS facade endpoint correctly (without it, the detected scheme is always HTTP).
- Constants: `OPENID_SCHEME_NAME = "OpenID"` (OAuth2 authorization-code flow), `BEARER_TOKEN_SCHEME_NAME = "AuthToken"`, `BASIC_AUTH_SCHEME_NAME = "BasicAuth"`, `API_KEY_AUTH_SCHEME_NAME = "X-API-Key"` (header).

## Quick Start

Add the starter (the module README shows the full Maven setup), enable springdoc, and set at least the required properties:

```yaml
springdoc:
  api-docs:
    enabled: true

swagger:
  oauth:
    authorization-url: https://accounts.example.com/o/oauth2/v2/auth
    token-url: https://oauth2.example.com/token
    scopes:
      - openid
      - profile
  api-info:
    title: Orders API
    version: 1.0.0
    contact:
      name: API Team
      email: api@example.com
```

That is all — the `OpenAPI` bean with four security schemes and the API info block above appears in `/v3/api-docs` and Swagger UI automatically.

## Examples

### Security schemes offered to Swagger UI

All four schemes are always registered in the `Components` (they are free until a controller references them):

| Constant | Value | Scheme type shown in Swagger UI |
|---|---|---|
| `OPENID_SCHEME_NAME` | `OpenID` | OAuth2 authorization-code flow, scoped from `swagger.oauth.scopes`; requests the `id_token` (`x-tokenName` extension) instead of the access token, which is not a JWT at Google |
| `BEARER_TOKEN_SCHEME_NAME` | `AuthToken` | HTTP bearer — token input form |
| `BASIC_AUTH_SCHEME_NAME` | `BasicAuth` | HTTP basic — username/password form |
| `API_KEY_AUTH_SCHEME_NAME` | `X-API-Key` | API key in the `X-API-Key` header |

A scheme only affects requests after a controller declares it, e.g.:

```java
import guru.nicks.commons.swagger.OpenApiAuth;

@OpenApiAuth
@RestController
public class OrderController {
    // endpoints now offer all four auth options in Swagger UI
}
```

### Overriding the OpenAPI bean

Define your own `OpenAPI` bean to take over completely — the auto-configured one steps aside:

```java
import io.swagger.v3.oas.models.OpenAPI;

@Bean
public OpenAPI customOpenApi() {
    // this bean wins over the one from CommonsSwaggerAutoConfiguration
    return new OpenAPI();
}
```

## Notes

- The whole configuration is skipped unless `springdoc.api-docs.enabled=true` (`@ConditionalOnProperty`).
- Security scheme names must not contain whitespaces, otherwise editors such as `https://editor.swagger.io` complain about the generated spec.
- The OAuth2 flow URLs and scopes come from `SwaggerProperties.OAuth`; `oauth` and `apiInfo` (including `contact`) are validated as `@NotNull`, so an incomplete configuration fails at startup.
- The schemes alone do nothing: they must be referenced by controllers (via [OpenApiAuth](../OpenApiAuth.md) or `@SecurityRequirement`) for Swagger UI to pass credentials to the server.
- To disable the auto-configuration entirely, exclude it: `@SpringBootApplication(exclude = CommonsSwaggerAutoConfiguration.class)`.

## See Also

- [OpenApiAuth](../OpenApiAuth.md) — one-annotation way to reference all four schemes
- [SwaggerProperties](../domain/SwaggerProperties.md) — the `swagger.*` configuration properties
- [OpenApiPageable](../OpenApiPageable.md) — documents `Pageable` parameters
- [OpenApiResponse](../OpenApiResponse.md) — ready-made response-code annotations
- [Module README](../../../../../../README.md)
