[@botocrat/poller](https://npmjs.com/package/@botocrat/poller) has been created for polling telegram api server. 

The library calls .getUpdates every x miliseconds and passes updates to the bot handler(_the bot variable below_)


However, polling is not suggested in production because it increases use of resources and creates latency. Read [[Receiving Updates by Webhook]] instead.

```typescript
import bot from "./bot.js"
import client from "./client.js"
import createPoller from "@botocrat/poller"

createPoller(bot, client, 1000).poll()
```