# Channels and images

Common options are shown below. Check each SDK for aliases and additional settings.

| Provider | Common settings | Images |
| --- | --- | --- |
| `onebotv11` | endpoint; group_id or user_id; optional access_token | Base64, HTTPS |
| `qqbot` | app_id, app_secret, target OpenID, target_type; message_id or event_id to reply | One Base64 image with plain text; HTTPS Markdown |
| `telegram` | token, chat_id | Base64, HTTPS; one photo or 2–10 in album |
| `discord` | webhook | Base64, HTTPS; up to 10 |
| `smtp` | host, user, password; To (Go/JVM) or to (Node) | Inline Base64 MIME or HTTPS links |
| `lark` | webhook; optional keyword, sign | Uploaded feishu:img_… key |
| `bark` | device_key; optional base_url | One HTTPS preview |
| `dingtalk` | token; optional secret | HTTPS Markdown |
| `gotify` | url, token | HTTPS Markdown |
| `ntfy` | url, topic; optional authentication | HTTPS Markdown |
| `pushdeer` | pushkey; optional url | HTTPS |
| `pushplus` | token; channel controls image support | HTTPS on WeChat |
| `serverchan` | sckey | HTTPS |
| `serverchanturbo` | sctkey; optional channel, openid | HTTPS |
| `wechatworkapp` | corpid, corpsecret, agentid, touser; media_id for article cover | HTTPS article with uploaded cover ID |
| `wechatworkbot` | key; link for cover delivery | One HTTPS cover |
| `wpush` | apikey; optional channel, topic_code | HTTPS on WeChat or mail |
| `qmsg` | key; optional mode, qq | Text only |
| `custom` | url; optional method, headers, data, datatype where supported | Text only |

- Base64 channels accept raw Base64, a matching data URI, or `base64://`. Use PNG, JPEG, GIF or WebP. Decoded limits: 10 MiB per image and 25 MiB total; providers can impose stricter limits.
- QQ Bot uses OpenIDs. Proactive delivery requires permission and explicit `allow_proactive`.
- A photo album is not arbitrary rich layout. Telegram’s rich API supports ordered text and HTTPS images; a regular photo or album uses captions.
- Use HTTPS/WSS outside loopback. Do not enable global Android cleartext to test OneBot.

[Python](https://github.com/wess09/OpenPush) · [Go](https://github.com/wess09/OpenPush/tree/main/go) · [Kotlin/Java](https://github.com/wess09/OpenPush/tree/main/java) · [Node.js](https://github.com/wess09/OpenPush/tree/main/js)

[简体中文](渠道与图文) · [Home](Home)