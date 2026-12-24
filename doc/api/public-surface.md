# osrv Public Surface

This page lists the stable package entrypoints and exports intended for application code.

## Importable Entry Points

These are the supported public import paths:
- `package:osrv/osrv.dart`
- `package:osrv/websocket.dart`
- `package:osrv/runtime/dart.dart`
- `package:osrv/runtime/node.dart`
- `package:osrv/runtime/bun.dart`
- `package:osrv/runtime/deno.dart`
- `package:osrv/runtime/cloudflare.dart`
- `package:osrv/runtime/vercel.dart`
- `package:osrv/runtime/netlify.dart`

Everything under `package:osrv/src/...` is implementation detail unless it is re-exported through one of the entrypoints above.

## `package:osrv/osrv.dart`

Stable exports:

```dart
Headers
HttpMethod
Request
RequestInit
Response
ResponseInit

RuntimeCapabilities
RuntimeConfigurationError
RuntimeStartupError
UnsupportedRuntimeCapabilityError
RuntimeExtension
RequestContext
ServerLifecycleContext
Runtime
RuntimeInfo
Server
ServerFetch
ServerHook
ServerErrorHook
```

## `package:osrv/websocket.dart`

Stable exports:

```dart
WebSocket
WebSocketEvent
WebSocketException
WebSocketConnectionClosed
TextDataReceived
BinaryDataReceived
CloseReceived
WebSocketHandler
WebSocketRequest
```

## Runtime Family Entrypoints

### `package:osrv/runtime/dart.dart`

```dart
DartRuntimeExtension
serve
```

### `package:osrv/runtime/node.dart`

```dart
NodeRuntimeExtension
serve
```

### `package:osrv/runtime/bun.dart`

```dart
BunRuntimeExtension
serve
```

### `package:osrv/runtime/deno.dart`

```dart
DenoRuntimeExtension
serve
```

### `package:osrv/runtime/cloudflare.dart`

```dart
CloudflareRuntimeExtension
CloudflareExecutionContext
cloudflareWaitUntil
defineFetchExport
```

### `package:osrv/runtime/vercel.dart`

```dart
VercelRuntimeExtension
VercelFunctions
VercelRuntimeCache
defineFetchExport
```

### `package:osrv/runtime/netlify.dart`

```dart
NetlifyRuntimeExtension
NetlifyContext
defineFetchExport
```

## What Not To Import

Do not build application code against:
- `package:osrv/src/core/...`
- `package:osrv/src/runtime/...`
- JS interop files
- request/response bridge files
- preflight or probe helpers
- runtime host implementation files

Those files are intentionally allowed to change faster than the public package contract.

## Recommended Usage

Serve-based:

```dart
import 'package:osrv/osrv.dart';
import 'package:osrv/runtime/node.dart';

Future<void> main() async {
  final runtime = await serve(
    server,
    host: '127.0.0.1',
    port: 3000,
  );

  print(runtime.url);
}
```

Entry-export:

```dart
import 'package:osrv/osrv.dart';
import 'package:osrv/runtime/cloudflare.dart';

void main() {
  defineFetchExport(
    server,
  );
}
```
