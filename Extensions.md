# Add an adapter

Python has a runtime plugin API. Go, JVM and Node.js extension points below are source contribution paths, not Python plugin loading in other SDKs.

## Python

Register a provider object on an `OpenPush()` client. Implement `name`, `capabilities`, and `send(message, context)`. Reject unsupported formats before network I/O. Use `context.request` for HTTPS, no redirects and SDK timeouts; return `True` only after validating API-level acceptance.

```toml
[project.entry-points."openpush.providers.v1"]
sample_inbox = "sample_package:make_provider"
```

Use a zero-argument factory returning a matching provider instance. `openpush providers --plugins` lists installed plugin names without importing them; explicitly load trusted names with `client.load_plugin(...)`.

## Built-in adapters

- **Go:** extend [`go/client.go`](https://github.com/wess09/OpenPush/blob/main/go/client.go) and reuse `SendContext` cancellation and existing transports. From `go/`: `go test -count=1 ./...` and `go vet ./...`.
- **Kotlin/JVM:** update the [shared Kotlin implementation](https://github.com/wess09/OpenPush/tree/main/java/src/main/kotlin/dev/openpush); preserve Java interop, use `sendAsync` on Android. From `java/`: `mvn install` and `mvn -f tests/pom.xml verify`.
- **Node.js:** add the adapter to [`js/lib`](https://github.com/wess09/OpenPush/tree/main/js/lib), wire `index.cjs` and update `index.d.ts`. From `js/`: `npm ci --ignore-scripts` and `npm test`.
- **Shared checks:** add acceptance and rejection fixtures, and test unsupported content (no request), timeouts and credential redaction. Python: `uv run --locked python -m unittest discover -s tests -v`.

[简体中文](扩展与适配) · [Home](Home)