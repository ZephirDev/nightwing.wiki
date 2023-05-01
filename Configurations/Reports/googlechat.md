## Examples

```yaml
reports:
  my.googlechat.channel:
    type: googlechat
    webhook: https://...
```

## Parameters

This report inherit of [basic_report](https://github.com/ZephirDev/nightwing/wiki/basic_report).

- `type` must be always `googlechat`
- `webhook` is the google chat channel incoming webhook. It's only available for enterprise google chat users. You can follow [this guide first step](https://developers.google.com/chat/how-tos/webhooks#create_a_webhook) to create one.
