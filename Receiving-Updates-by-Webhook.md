[@botocrat/express](https://npmjs.com/@botocrat/express) allows creating express middleware to receive POST requests from telegram.

![creating middleware diagram](https://user-images.githubusercontent.com/17167342/153930514-b395fbd5-18ad-4aa4-9574-dc16e4ac30d7.png)

Library removes existing webhook and creates new webhook via [client](https://npmjs.com/@botocrat/telegram) once you start express server (by `.listen(port)`)

```typescript

// /middlewares/bot.js
import createMiddleware from "@botocrat/express"
import bot from "../bot.js"
import client from "../client.js"

export default createMiddleware({
  bot, client,
  url: "http://botocrat.myfancybotdomain.com/" + BOT_TOKEN,
})
```

![receiving updates diagram](https://user-images.githubusercontent.com/17167342/153932146-a43b8ca5-95a2-47b5-817f-50aedd87a1e8.png)

```typescript

// index.js
import botApp from "./middlewares/bot.js"
import express from "express"

express()
  .use("/" + BOT_TOKEN, botApp) // plug middleware
  .get("/", (req, res) => {
    res.send("This is an express server.")
  })
  .listen(80)