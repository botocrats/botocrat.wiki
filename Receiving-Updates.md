You have to create a telegram client and bind to Botocrat application.
Botocrat has [@botocrat/telegram](https://npmjs.com/@botocrat/telegram) package to create clients.

```typescript
//client.js
import { createClient } from "@botocrat/telegram"

const client = createClient({
  token: TELEGRAM_BOT_TOKEN, 
  debug: (error) => console.log(error)
})
```

Then you can use poller or webhook to get updates.

- [[Receiving Updates by Polling]] suggested for development.
- [[Receiving Updates by Webhook]] suggested for production.