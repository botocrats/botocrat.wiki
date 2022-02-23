
## Methods

Following methods are decorating send parameters in response context.

| Method | Description |
|-|-|
| .to(_chat_id_) | Sets chat_id |
| .wait(_miliseconds_) | Allows waiting before sending message |
| .silent | Sets `disable_notification: true` |
| .allow | Sets `allow_sending_without_reply: true` |
| .protect | Sets `protect_content: true` |

* These decorators will not inherited by the new context created

## Understanding Wait Method

+ Wait should used before sending.
+ Sending a message resets waiting timeout.


```typescript
res.wait(1000).send("Hello")
```

### Wait after send (no-effect)

🗑 Wait after send has no effect.
```typescript
res.send("Hello").wait(1000)
```

### Repetitive Wait (overwrites)

Following code waits `1500`_ms_ before sent
```typescript
res.wait(1000).wait(1500).send("Hello")
```

### Consecutive calls (where bugs occur)

At the following example; both "Hello" and "World" waits `1000`_ms_ before sent.

```typescript
res.wait(1000).send("Hello")
  .wait(1000).send("World")
```

Program immediately sends "World" and waits `1000`_ms_ before sending "Hello".

```typescript
res.wait(1000).send("Hello")
  .send("World")
```

### Consecutive calls (the proper way)

Program waits `1000`_ms_ before sending "Hello". 

After telegram responds, program waits `1000`_ms_ again

then sends "World"
```typescript
res.wait(1000).send("Hello")
  .sent.wait(1000).send("World")
```
