# Install and verify

Python 3.11+, Go 1.20+, Node.js 20+. Use JDK 17+ for the JVM build. **The Node.js SDK is not published to npm**: use a source checkout, not `npm install openpush`.

```sh
python -m pip install openpush==0.1.0
openpush providers
# Go: from an existing module
go get github.com/wess09/OpenPush/go@v0.1.0
# Node: from your app, pointing at a source checkout
npm install --install-links /path/to/OpenPush/js
```

```kotlin
repositories { mavenCentral() }
dependencies { implementation("io.github.wess09:openpush:0.1.0") }
```

The [PyPI release](https://pypi.org/project/openpush/0.1.0/) and [Maven Central package](https://central.sonatype.com/artifact/io.github.wess09/openpush/0.1.0) are public. If a Go proxy has not indexed the Git tag yet, retry later or use direct mode without disabling verification. On Android, use the [separate AAR build](https://github.com/wess09/OpenPush/tree/main/java#android-80-api-26) (API 26+), not the JVM JAR.

## Verify one send without network access

```python
from openpush import Capabilities, Message, OpenPush

class LocalInbox:
    name = "local_inbox"
    capabilities = Capabilities()
    messages = []

    def send(self, message, context):
        self.messages.append(message.combined)
        return True

inbox = LocalInbox()
client = OpenPush()
client.register(inbox)
client.send("local_inbox", Message(title="Build passed", text="Ready for review."))
assert len(inbox.messages) == 1
print(inbox.messages[0])
```

## Configure a destination

Save this as `openpush.toml` and supply the values via the process environment. `openpush send --help` lists message and image options.

```toml
[profiles.team]
provider = "telegram"
token = "env:TELEGRAM_BOT_TOKEN"
chat_id = "env:TELEGRAM_CHAT_ID"
```

[简体中文](快速上手) · [Home](Home)