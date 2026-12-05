# OpenApiResponse

`guru.nicks.commons.swagger.OpenApiResponse` — module `swagger-starter`.

A holder interface of ready-made `@ApiResponse` annotations for common HTTP status codes, so controller methods stay terse and descriptions stay consistent across the API. Use its nested annotations instead of hand-writing `@ApiResponse` on every endpoint.

## Overview

- Interface with nested annotations (each targets methods and annotation types, runtime retention):
    - `@Ok` — 200, "Success".
    - `@Created` — 201, "Resource created".
    - `@NoContent` — 204, "Resource deleted" (void schema).
    - `@PartialContent` — 206, "Paginated content".
    - `@EtagMatched` — 304, "Server has the same resource version as client's ETag header" (void schema).
    - `@NotFound` — 404, "Resource not found", JSON body schema: `BusinessExceptionDto`.
    - `@Conflict` — 409, "Operation not allowed in current resource state", JSON body schema: `BusinessExceptionDto`.
- Error responses (`NotFound`, `Conflict`) document the JSON error payload produced by the REST layer (`guru.nicks.commons.rest.dto.BusinessExceptionDto` from another module of this project — referenced here as inline code only).

## Quick Start

```java
import guru.nicks.commons.swagger.OpenApiResponse;

import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {

    @OpenApiResponse.NotFound
    @OpenApiResponse.NoContent
    @DeleteMapping("/orders/{orderId}")
    public void deleteOrder(@PathVariable UUID orderId) {
        // 404 and 204 documented with proper descriptions and schemas
    }
}
```

## Examples

### Documenting success and error codes together

Compose several nested annotations on one method:

```java
import guru.nicks.commons.swagger.OpenApiResponse;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@OpenApiResponse.NotFound
@OpenApiResponse.Conflict
@OpenApiResponse.Ok
@GetMapping("/orders/{orderId}")
public OrderDto getOrder(@PathVariable UUID orderId) {
    // 200, 404 and 409 all appear in the OpenAPI spec
}
```

### Paginated and conditional endpoints

```java
import guru.nicks.commons.swagger.OpenApiResponse;

@OpenApiResponse.PartialContent
@GetMapping("/orders")
public Page<OrderDto> listOrders() {
    // 206 - paginated content
}

@OpenApiResponse.EtagMatched
@GetMapping("/orders/{orderId}")
public ResponseEntity<OrderDto> getOrderWithEtag() {
    // 304 - client's ETag matches the server-side resource version
}
```

## Notes

- The annotations only enrich the OpenAPI spec — they do not change runtime behavior; actual status codes are produced by controller/exception-handling code.
- 204 and 304 are declared with a `Void` schema (no response body); 404 and 409 declare a JSON `BusinessExceptionDto` body.
- Being plain `@ApiResponse` meta-annotations, they compose freely with springdoc annotations (`@Operation`, custom `@ApiResponses`) if a specific endpoint needs extra detail.

## See Also

- [OpenApiAuth](OpenApiAuth.md) — authentication annotations for the same controllers
- [OpenApiPageable](OpenApiPageable.md) — pairs with `OpenApiResponse.PartialContent` on paginated endpoints
- [CommonsSwaggerAutoConfiguration](config/CommonsSwaggerAutoConfiguration.md) — the OpenAPI setup
- [Module README](../../../../../README.md)
