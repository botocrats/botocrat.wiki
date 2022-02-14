Service messages can be handled via `.on(SERVICE_MESSAGE_TYPE, callback)` method

These are the messages that have specific keys in following list:

- `new_chat_members` `left_chat_member` `new_chat_title` 
- `new_chat_photo` `delete_chat_photo` 
- `group_chat_created` `supergroup_chat_created` `channel_chat_created`
- `message_auto_delete_timer_changed` `migrate_to_chat_id` `migrate_from_chat_id`
- `successful_payment` `proximity_alert_triggered` 
- `voice_chat_scheduled` `voice_chat_started` `voice_chat_ended` `voice_chat_participants_invited`

```typescript
//bot.js
import Botocrat from "@botocrat/core"
import { ITMessage } from '@botocrat/telegram'

const bot = new Botocrat()
  .on('left_chat_member', ({from, left_chat_member}, res) => {
    res.delete()
    res.send(left_chat_member.first_name + " disconnected.")
  })
  .get("message", (req: ITMessage, res) => 
    res.reply("Hello"))
```