# [Nicks.Guru](https://nicks.guru) Commons Swagger Starter

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/swagger-starter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/swagger-starter?label=&color=orange&cacheSeconds=10800)

Swagger helpers.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261216.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
<dependency>
    <groupId>guru.nicks.commons</groupId>
    <artifactId>swagger-starter</artifactId>
</dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-swagger-starter/apidocs).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure,
so `guru.nicks.commons.swagger.OpenApiAuth` lives at `docs/guru/nicks/commons/swagger/OpenApiAuth.md`).

#### `guru.nicks.commons.swagger` — annotations

| Class                                                                 | Purpose                                                                                                  |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| [OpenApiAuth](docs/guru/nicks/commons/swagger/OpenApiAuth.md)         | Class-level annotation exposing all four auto-configured security schemes to Swagger UI                  |
| [OpenApiPageable](docs/guru/nicks/commons/swagger/OpenApiPageable.md) | Documents `page` / `size` / `sort` query parameters injected by Spring Data `Pageable`                   |
| [OpenApiResponse](docs/guru/nicks/commons/swagger/OpenApiResponse.md) | Ready-made `@ApiResponse` annotations for common HTTP status codes (incl. `BusinessExceptionDto` errors) |

#### `guru.nicks.commons.swagger.config` — auto-configuration

| Class                                                                                                        | Purpose                                                                                   |
|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| [CommonsSwaggerAutoConfiguration](docs/guru/nicks/commons/swagger/config/CommonsSwaggerAutoConfiguration.md) | Registers the `OpenAPI` bean: four security schemes, API info, hidden principal arguments |

#### `guru.nicks.commons.swagger.domain` — properties

| Class                                                                            | Purpose                                                                                  |
|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| [SwaggerProperties](docs/guru/nicks/commons/swagger/domain/SwaggerProperties.md) | `swagger.*` properties: OAuth flow URLs/scopes, API title, description, contact, license |

## Production Warning

The autoconfiguration activates whenever `springdoc.api-docs.enabled=true` (the SpringDoc default). The OpenAPI bean,
Swagger UI and `/v3/api-docs` expose the application's internal API surface, so make sure to set
`springdoc.api-docs.enabled=false` in production (e.g. in a prod-only properties profile), or gate the whole starter
behind a non-prod Maven profile / Maven scope.

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time
offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2027 [nicks.guru](https://nicks.guru). All rights reserved.
