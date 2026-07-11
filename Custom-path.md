Just like the [Message template](https://github.com/icealtria/obsidian-telegram-inbox/wiki/Message-template), you can use the template to generate the path.

## Available template variables

- `message_id`: Unique identifier of the message.
- `date`: Date when the message was sent (Format: YYYY-MM-DD).
- `time`: Time when the message was sent (Format: HH-mm).
- `user_id`: Unique identifier of the sender.
- `name`: Full name of the sender.
- `first_name`: First name of the sender.
- `origin_name`: Name of the forward source. Note: If the message is not forwarded, this defaults to the sender's name.

## Example
Default:
```
Telegram-Inbox.md
```
By Source: 
```
Telegram/{{origin_name}}/{{date}}.md
```
> Note: Any characters invalid for filenames (like / \ : * ? " < > |) will be automatically replaced with ~, to ensure the path is valid.
