# Edge API Security Policy Engine

A Java trace-driven API policy engine that applies per-IP rate limiting, authentication and object-level authorization, and request-schema validation in a fixed order. Each request produces an allow or deny decision with a status code and reason.

## My contribution and provided code

I implemented the token-bucket limiter, authentication/BOLA check, positive-allowlist schema check, and ordered `evaluate` pipeline in `EdgePolicy.java`. The course supplied `Main.java`, the `Makefile`, and five request traces. The harness parses traces and prints decisions and aggregate statistics; it is not my implementation.

## Build and run

Requirements: a JDK and `make`. No external Java libraries are needed.

```sh
make
java Main test_tr/clean.trace
make test
```

Without `make`, compile and run directly:

```sh
javac -Xlint:all -Werror Main.java EdgePolicy.java
java Main test_tr/mixed.trace
```

`make test` runs `clean`, `ratelimit`, `bola`, `schema`, and `mixed` traces.

## Verification

The five supplied traces cover normal requests, bursts and refill, missing or invalid credentials, cross-owner access, malformed bodies, and the combined policy order. The mixed trace contains three requests from one attacker IP in 20 ms with capacity 2: the first fails BOLA, the second fails schema, and the third returns 429 before later checks run. A request from a different IP succeeds.

## Policy order

1. Rate limit: a depleted per-IP bucket returns 429.
2. Authentication/BOLA: absent credentials return 401; invalid route or cross-owner access returns 403.
3. Schema: invalid method, route, or body returns 400.
4. Only a request that passes every stage returns 200 with the authenticated user ID.

The limiter consumes a token before later checks. This is intentional for the assignment's defense pipeline: repeatedly invalid requests still count toward an IP's request rate.
