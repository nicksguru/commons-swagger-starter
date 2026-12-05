# OpenApiPageable

`guru.nicks.commons.swagger.OpenApiPageable` — module `swagger-starter`.

Method-level annotation that documents the `page`, `size` and `sort` query parameters injected by Spring Data's `Pageable`. Add it to any controller method accepting a `Pageable`, and hide the raw argument from the spec with `@Parameter(hidden = true)`.

## Overview

- Meta-annotated with `@Parameters` describing three query parameters:
    - `size` — maximum number of results on page; fewer items than requested does not mean there are no more (check the `last` flag in the response).
    - `page` — page index starting with 0 (example shown: `0`); default is page 0.
    - `sort` — criteria in the `property` / `property,asc` / `property,desc` format; ignored for full-text search (results are sorted by relevance); a non-existent property results in HTTP 400.
- Targets methods and other annotation types (`ElementType.METHOD`, `ElementType.ANNOTATION_TYPE`), retained at runtime.
- The `sort` parameter deliberately has no `example` value — an example with a non-existent field would make searches fail with HTTP 400.

## Quick Start

```java
import guru.nicks.commons.swagger.OpenApiPageable;

import io.swagger.v3.oas.annotations.Parameter;
import org.springframework.data.domain.Pageable;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@OpenApiPageable
@GetMapping("/orders")
public Page<OrderDto> listOrders(@Parameter(hidden = true) Pageable pageable) {
    // 'page', 'size' and 'sort' are documented as query parameters
    return orderService.findOrders(pageable);
}
```

## Examples

### Grouping with other parameter annotations

`OpenApiPageable` composes with regular `@Parameter` / `@Parameters` annotations on the same method:

```java
import guru.nicks.commons.swagger.OpenApiPageable;

import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.enums.ParameterIn;
import org.springframework.data.domain.Pageable;

@OpenApiPageable
@GetMapping("/orders/search")
public Page<OrderDto> searchOrders(
        @Parameter(in = ParameterIn.QUERY, description = "Full-text search query")
        @RequestParam String q,
        @Parameter(hidden = true) Pageable pageable) {
    // both the custom 'q' parameter and the pageable parameters appear in Swagger UI
}
```

## Notes

- Without `@Parameter(hidden = true)` on the `Pageable` argument, springdoc renders the argument as a confusing object schema in addition to the query parameters.
- For full-text-search endpoints the `sort` parameter is ignored — results are always ordered by relevance; document this expectation in the endpoint description if needed.
- Passing a non-existent property in `sort` makes Spring Data reject the request with HTTP status 400.

## See Also

- [CommonsSwaggerAutoConfiguration](config/CommonsSwaggerAutoConfiguration.md) — the OpenAPI setup this annotation plugs into
- [OpenApiAuth](OpenApiAuth.md) — authentication for the same controllers
- [OpenApiResponse](OpenApiResponse.md) — pair it with `OpenApiResponse.PartialContent` for paginated endpoints
- [Module README](../../../../../README.md)
