## Examples

```yaml
reports:
  my.smtp:
    type: smtp
    host: smtp.office365.com
    port: 587
    username: ""
    password: ""
    from: "this-nightwing-instance@outlook.fr"
    to: "my-mail@outlook.fr"
```

## Parameters

This report inherit of [basic_report](https://github.com/ZephirDev/nightwing/wiki/basic_report).

- `type` must be always `smtp`
- `host` is the stmp server host or ip
- `port` is the stmp server port
- `from` is the email that nightwing use to indentify himself as sender of the mail.
- `to` is the user that need to be notify by the message.

It's only required when you need to auth to the smtp server:

- `username` is the user username
- `password` is the user password
