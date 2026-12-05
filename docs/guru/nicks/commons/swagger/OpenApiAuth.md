# OpenApiAuth

`guru.nicks.commons.swagger.OpenApiAuth` — module `swagger-starter`.

Class-level annotation that lets Swagger UI users authenticate with any of the security schemes registered by [CommonsSwaggerAutoConfiguration](config/CommonsSwaggerAutoConfiguration.md). Put it on a controller to make Swagger UI pass the chosen credentials (JWT, API key, basic auth) to the server on every call.

## Overview

- Meta-annotated with four `@SecurityRequirement` entries matching the auto-configured schemes:
    - `OpenID` (`CommonsSwaggerAutoConfiguration.OPENID_SCHEME_NAME`) — OAuth2 / OpenID Connect
    - `AuthToken` (`CommonsSwaggerAutoConfiguration.BEARER_TOKEN_SCHEME_NAME`) — bearer JWT
    - `X-API-Key` (`CommonsSwaggerAutoConfiguration.API_KEY_AUTH_SCHEME_NAME`) — API key header
    - `BasicAuth` (`CommonsSwaggerAutoConfiguration.BASIC_AUTH_SCHEME_NAME`) — HTTP basic
- Targets classes only (`ElementType.TYPE`), retained at runtime.
- Without this annotation (or an explicit `@SecurityRequirement`), Swagger UI shows the schemes but never sends the credentials to the server.

## Quick Start

```java
import guru.nicks.commons.swagger.OpenApiAuth;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@OpenApiAuth
@RestController
public class OrderController {

    @GetMapping("/orders")
    public List<OrderDto> listOrders() {
        // Swagger UI now offers all four auth options for this endpoint
    }
}
```

## Examples

### Selective authentication per controller

Only annotated controllers advertise the security requirements — public endpoints stay clean:

```java
import guru.nicks.commons.swagger.OpenApiAuth;

@OpenApiAuth
@RestController
@RequestMapping("/admin")
public class AdminController {
    // authenticated endpoints
}
```

### Equivalent explicit form

The annotation is exactly shorthand for:

```java
import io.swagger.v3.oas.annotations.security.SecurityRequirement;

@SecurityRequirement(name = "OpenID")
@SecurityRequirement(name = "AuthToken")
@SecurityRequirement(name = "X-API-Key")
@SecurityRequirement(name = "BasicAuth")
@RestController
public class OrderController {
}
```

Prefer [OpenApiAuth](OpenApiAuth.md) to keep the scheme names in one place.

## Notes

- The annotation only affects the OpenAPI spec; server-side security (Spring Security) must be configured separately.
- The scheme names come from `CommonsSwaggerAutoConfiguration` constants — if you override the `OpenAPI` bean with different scheme names, the annotation must be replaced by explicit `@SecurityRequirement` entries.
- The `OpenID` scheme requests the `id_token` (via the `x-tokenName` extension), not the access token — at Google the latter is not a JWT.

## See Also

- [CommonsSwaggerAutoConfiguration](config/CommonsSwaggerAutoConfiguration.md) — registers the referenced security schemes
- [SwaggerProperties](domain/SwaggerProperties.md) — OAuth flow URLs and scopes
- [OpenApiResponse](OpenApiResponse.md) — response-code annotations for the same controllers
- [Module README](../../../../../README.md)
