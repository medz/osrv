## Unreleased

## 0.7.0

- **Breaking** — Upgraded to `ht` 0.6.1. Use strings for `Request.method` and
  `RequestInit.method`, for example `'POST'` or `HttpMethod.post.value`.
  A body is now a byte stream. Use `body` or `body.stream()` in place of the
  former `body.stream` getter.
- The Node adapter accepts extension methods such as `PROPFIND` without
  eagerly reading the request body.
- Dart multipart parsing rejects parts whose disposition is not `form-data`.
- WebSocket adapters use the dedicated 101 response from `ht`. Applications
  still upgrade through `context.webSocket!.accept(...)`.

## 0.6.0

### Runtime

- Added first-class websocket support to the shared `osrv` surface through
  `RequestContext.webSocket` and `context.webSocket!.accept(...)`.
- Implemented websocket handling for the `dart`, `node`, `bun`, `deno`, and
  `cloudflare` runtime families while keeping `vercel` and the current
  `netlify` runtime family explicitly unsupported.
- Added the dedicated `package:osrv/websocket.dart` entrypoint for
  websocket-specific public types.

### Testing

- Added black-box integration suites for `bun`, `node`, `deno`, and
  `cloudflare`, each backed by runtime-specific app fixtures and host-level
  websocket regression coverage.
- Added local CI execution through `./tool/ci_local.sh` and aligned the
  repository test layout around portable `test/` suites and host/runtime
  `integration_test/` suites.

### Documentation

- Expanded the runtime guides, capabilities matrix, public API docs, and
  websocket design notes to document the new websocket surface and runtime
  boundaries.

## 0.5.0

### Runtime

- Added the `deno` listener runtime entrypoint with `Deno.serve(...)` hosting,
  runtime preflight checks, typed `DenoRuntimeExtension` access, and a runnable
  Deno example.
- Added the `netlify` fetch-export runtime entrypoint with typed
  `NetlifyRuntimeExtension` access and Netlify request context integration.
- Expanded the documented runtime surface and examples to cover the new Deno and
  Netlify runtime families.

### Testing

- Added compile, host-preflight, and process coverage for the new Deno runtime.
- Added fetch-export coverage for the Netlify runtime entrypoint.

## 0.4.0

### Breaking Changes

- Adopted `ht ^0.3.1` across `osrv` and aligned the exported fetch surface with
  the `ht 0.3.x` request/response model.
- Re-exported `HttpMethod`, `RequestInit`, and `ResponseInit` from
  `package:osrv/osrv.dart`; downstream code should now use the `ht 0.3.x`
  construction patterns for `Request` and `Response`.
- Updated examples and runtime paths to use the new `Response(body, init)`
  semantics instead of the older helper-style response construction.

### Runtime

- Reworked Dart and web-family request entry paths to use runtime-backed
  `Request(...)` construction instead of eager bridge materialization.
- Reworked the Node request bridge so requests enter `Server.fetch` as soon as
  headers are available, while preserving streaming request bodies.
- Tightened Node request body streaming with lazy listener attachment,
  pause/resume backpressure propagation, discard-on-cancel draining, and
  non-deprecated abort detection.
- Streamlined Dart and Node response header writes, including repeated
  `set-cookie` preservation.
- Fixed fetch-export response bridging to preserve `Response.error()` semantics.

### Testing

- Added direct request-bridge coverage for Dart and web request hosts.
- Expanded Node runtime coverage for early request entry, streaming request
  bodies, request backpressure, cancel/discard behavior, and response header
  preservation.

## 0.3.0

### Breaking Changes

- Moved listener startup APIs into runtime-specific entrypoints. Use
  `package:osrv/runtime/dart.dart`, `package:osrv/runtime/node.dart`, and
  `package:osrv/runtime/bun.dart` for `serve(...)`.
- Removed the shared `RuntimeConfig` model and the core `serve(...)` dispatcher.
- Removed the shared fetch-entry surface from `package:osrv/esm.dart`. Use
  runtime-specific `defineFetchExport(...)` entrypoints from
  `package:osrv/runtime/cloudflare.dart` and
  `package:osrv/runtime/vercel.dart`.

### Fixes

- Isolated Cloudflare, Vercel, Node, and Bun runtime graphs so downstream
  consumers only compile the runtime they target.
- Fixed Vercel bootstrap expectations and docs around `@vercel/functions` and
  `globalThis.self` setup.
- Tightened runtime startup and preflight behavior, including Node startup
  gating and Bun host normalization.

### Tooling

- Expanded CI and test coverage for platform-specific runtime paths.
- Added compile-surface checks for native vs. JavaScript runtime entrypoints.

### Documentation

- Updated docs and examples to match the runtime-specific entrypoint model.

## 0.2.0

- Unified core API around `Server`, `RequestContext`, `Runtime`, and `serve(...)`.
- Implemented serve-based runtimes for `dart`, `node`, and `bun`.
- Implemented entry-export runtimes for `cloudflare` and `vercel` through `defineFetchExport(...)`.
- Added runtime capability model and typed runtime extensions.
- Added runtime example entries and finalized runtime/API documentation.

## 0.1.0

- Initial public release.
