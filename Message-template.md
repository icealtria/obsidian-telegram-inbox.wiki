Message template utilizes the [Mustache](https://mustache.github.io/) syntax for defining templates.

### Available template variables

The following data fields are available for use in custom message templates. Note that some fields may not exist for all messages:

* `message_id` — Unique identifier of the message.
* `origin_name` — Name associated with the origin of a forwarded message, if applicable.
* `origin_username` — Username associated with the origin of a forwarded message, if applicable.
* `text` — Message content.
* `date` — Message date in `YYYY-MM-DD` format.
* `time` — Message time in `HH:mm` format.
* `name` — Sender's display name.
* `username` — Sender's username, if available.
* `user_id` — Unique identifier of the sender.
* `origin_link` — Link to the original forwarded message, if available.
* `media` — Downloaded attachment.


> For `text` and `origin_link` you should use `{{{text}}}` or `{{&text}}` to avoid escape.

### Basic
```
{{{text}}} - {{time}}
```

### Conditional Statements
```
{{#origin_link}}
[link]({{&origin_link}})
{{/origin_link}}
```