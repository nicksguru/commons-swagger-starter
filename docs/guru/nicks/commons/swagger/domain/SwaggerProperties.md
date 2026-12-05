# SwaggerProperties

`guru.nicks.commons.swagger.domain.SwaggerProperties` — module `swagger-starter`.

Immutable configuration properties for the Swagger/OpenAPI page, bound from the `swagger.*` prefix by [CommonsSwaggerAutoConfiguration](../config/CommonsSwaggerAutoConfiguration.md). Configure it in `application.yml` — no code is needed.

## Overview

- Bound via `@ConfigurationProperties(prefix = "swagger")` with `@Validated` JSR-380 constraints: `oauth`, `apiInfo` and `apiInfo.contact` are `@NotNull`; URLs inside `oauth` are `@NotBlank`.
- Nested value objects (all Lombok `@Value` + `@Builder(toBuilder = true)`):
    - `OAuth` — `authorizationUrl`, `tokenUrl`, `refreshUrl` (optional), `scopes` (sorted `TreeSet<String>`, optional).
    - `ApiInfo` — `title`, `description`, `version`, `termsOfServiceUrl`, `license`, `licenseUrl`, `contact`.
    - `ApiInfo.Contact` — `name`, `url`, `email`.
- All fields are optional strings unless marked otherwise; omitted values render as empty fields in the OpenAPI info block.
- The class is `@NonFinal` on purpose — CGLIB creates a subclass to bind property values (nested classes do not need this).

## Quick Start

```yaml
swagger:
  oauth:
    authorization-url: https://accounts.example.com/o/oauth2/v2/auth
    token-url: https://oauth2.example.com/token
    refresh-url: https://oauth2.example.com/token  # optional
    scopes:
      - openid
      - profile
  api-info:
    title: Orders API
    description: Order management endpoints
    version: 1.0.0
    terms-of-service-url: https://example.com/tos
    license: Apache 2.0
    license-url: https://www.apache.org/licenses/LICENSE-2.0
    contact:
      name: API Team
      url: https://example.com
      email: api@example.com
```

Relaxed binding applies: camelCase property names in code (`authorizationUrl`) map to kebab-case keys in YAML (`authorization-url`).

## Examples

### Where the values end up

[CommonsSwaggerAutoConfiguration](../config/CommonsSwaggerAutoConfiguration.md) maps the properties onto the springdoc `Info` and OAuth2 `SecurityScheme` models:

| Property | OpenAPI element |
|---|---|
| `swagger.oauth.authorization-url` / `-token-url` / `-refresh-url` | authorization-code flow URLs of the `OpenID` scheme |
| `swagger.oauth.scopes` | flow scopes (name = description, sorted) |
| `swagger.api-info.title` / `-description` / `-version` | `Info` title / description / version |
| `swagger.api-info.terms-of-service-url` | `Info` terms of service |
| `swagger.api-info.license` / `-license-url` | `License` name / URL |
| `swagger.api-info.contact.*` | `Contact` name / URL / email |

### Injecting the properties elsewhere

The properties bean can be injected like any other:

```java
import guru.nicks.commons.swagger.domain.SwaggerProperties;

@RequiredArgsConstructor
@Service
public class OpenApiInfoService {

    private final SwaggerProperties swaggerProperties;

    public String apiTitle() {
        return swaggerProperties.getApiInfo().getTitle();
    }
}
```

## Notes

- `oauth` and `apiInfo` must be present (`@NotNull`), and `authorizationUrl` / `tokenUrl` must not be blank (`@NotBlank`) — a configuration missing them is rejected at startup, before the OpenAPI bean is built.
- Nested validation requires the `@Valid` annotations (Spring Boot 3.4 does not validate nested properties without them).
- `scopes` is a `TreeSet`, so scopes are always sorted alphabetically in the generated spec.

## See Also

- [CommonsSwaggerAutoConfiguration](../config/CommonsSwaggerAutoConfiguration.md) — consumes these properties to build the `OpenAPI` bean
- [OpenApiAuth](../OpenApiAuth.md) — references the `OpenID` scheme configured here
- [Module README](../../../../../../README.md)
