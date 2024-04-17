Message template utilizes the [Mustache](https://mustache.github.io/) syntax for defining templates.

### Available Data

The following data fields are available for use in custom message templates. Note that some fields may not exist for all messages:

-   `message_id`: The unique identifier of the message.
-   `origin_name`: The name associated with the origin of the forwarded message, if applicable.
-   `origin_username`: The username associated with the origin of the forwarded message, if applicable.
-   `text`: The main content of the message.
-   `date`: The date when the message was sent, formatted as "YYYY-MM-DD".
-   `time`: The time when the message was sent, formatted as "HH:mm".
-   `name`: The name of the sender of the message.
-   `username`: The username of the sender of the message, if available.
-   `user_id`: The unique identifier of the sender of the message.
-   `origin_link`: Represents the link associated with the origin of the forwarded message, if applicable.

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