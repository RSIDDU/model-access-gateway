# Model Access Gateway

A Java HTTP/1.1 gateway that validates plain-text chat requests, enforces per-user fixed-window rate limits, and forwards approved requests to a supplied local ELIZA model simulator.

## Architecture

The gateway reads a four-byte unsigned RFC 868 timestamp and divides it by 60. It builds a key `usage:<window>:<userId>`, then submits WHOIS tier lookup and Redis-compatible RESP2 INCR concurrently. Default accounts receive three attempts per window; registered accounts receive ten. Requests over the limit receive HTTP 429 without invoking the model. Atomic increments prevent lost counter updates under concurrent load.

## Contributions and attribution

My implementation completes seven scaffold methods in `Gateway.java`: `serve`, `readRequest`, `readLine`, `currentWindow`, `lookupTier`, `increment`, and the five-argument `writeResponse`. The instructor supplied the method scaffolds, implementation tutorials, server startup/configuration, helper methods, model client, launcher, registry, backend service implementations and ELIZA provider JAR. The supplied JAR is retained as a required runtime dependency, not a build artifact or my implementation.

## Run locally

Requires Java 21+ and Bash (with `wait -n` support; on macOS use a modern Bash if the system Bash is too old). From the repository root, in terminal one:

```sh
bash start.sh
```

In terminal two:

```sh
java Gateway.java
```

In terminal three:

```sh
curl -i -X POST -H 'X-User-ID: alice' -H 'Content-Type: text/plain' --data 'Hello' http://127.0.0.1:8080/chat
```

Default gateway port is 8080; use `java Gateway.java --port 18880` if it is occupied. Backend ports are 21037 (Time), 21043 (WHOIS), 21379 (RESP2), and 21904 (ELIZA). Stop services with Ctrl-C.

## Verification

A fresh execution using OpenJDK 21 with gateway port 18880 returned the following status codes (see `verification.txt`). These are selected integration checks, not an exhaustive compliance suite. Requests used fresh unknown user IDs for rate-limit tests. Run within one 60-second window.

## Limitations and future improvements

The gateway implements a restricted HTTP subset, not a production HTTP server. The supplied model is a simulator, and the supplied counter service is in-memory. Fixed windows permit bursts across window boundaries. The current header reader checks its cumulative limit after completing a line, so a long unterminated line can consume more memory than intended; enforce the limit during each byte read in a future revision. The parser should also reject whitespace-only header names after trimming. These are code-review findings, not claims of previously fixed bugs.
