![Botocrat animation](https://user-images.githubusercontent.com/17167342/153958213-f187f568-47c2-4b49-b15d-17730b184d32.gif)

## Quick Start

```bash
npm i @botocrat/core @botocrat/telegram @botocrat/poller --save
```

```typescript
import Botocrat from "@botocrat/core"
import createClient from "@botocrat/telegram"
import poller from "@botocrat/poller"

const client = createClient({token: TELEGRAM_BOT_TOKEN})

const bot = new Botocrat()
  .get("message", (req, res) => 
    res.reply("Hello " + req.from.first_name))

poller(bot, client).poll()

```

Contents
----

- [[Handling Updates]] (.get)
- [Handling Service Messages](Service-Messages) (.on)
- [[Middlewares]] (.use)
- [[Handling Commands]] (Commands)
- [[Receiving Updates]]
- * [[Receiving Updates by Polling]]
- * [[Receiving Updates by Webhook]]
- [[Message Context]]
- * [[Response Context Decorators]]
- * [[State Manager]]
