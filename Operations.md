# Credentials and delivery

- Supply tokens at runtime. The CLI expands `env:NAME` values. Keep credentials out of Git, logs, screenshots and distributed apps. Rotate leaks with the provider.
- Treat webhooks, destinations and mail relays as trusted operator configuration. Prefer HTTPS/WSS and encrypted SMTP; do not let untrusted messages choose endpoints or headers.
- An accepted receipt means the provider took the request, not that a recipient saw it. Some providers return no message ID.
- **Invalid configuration:** check the provider, required options, recipient IDs and permissions. For OneBot, select exactly one target.
- **Unsupported content:** choose a supported representation; do not assume images are silently dropped.
- **Provider rejection:** an HTTP 2xx can still contain a business error. Check the provider’s success field; follow its guidance for HTTP 429.
- **Timeout or unconfirmed response:** delivery may already have occurred. Check before retrying.

Use [shared contract fixtures](https://github.com/wess09/OpenPush/tree/main/tests/fixtures) and local fake transports for tests, not live accounts.

[简体中文](凭据与排错) · [Home](Home)