Just like the [Messagetemplate](https://github.com/icealtria/obsidian-telegram-inbox/wiki/Message-template), you can use the template to generate the path.

## Available Data

- `date`: The date when the message was sent, formatted as "YYYY-MM-DD".
- `user_id`: The unique identifier of the sender of the message.
- `name`: The name of the sender of the message.
- `origin_name`: The name associated with the origin of the forwarded message.

### Example
```
Telegram-Inbox.md
```
```
Telegram/{{origin_name}}/{{date}}.md
```
