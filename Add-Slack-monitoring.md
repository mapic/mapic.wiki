## How to add live monitoring to your Slack channel
1. Create "Incoming Webhook" in your [Slack admin](https://slack.com/apps/A0F7XDUAZ-incoming-webhooks).
2. Add `hook url`, `token` and point the `baseurl` to your mapic domain, in your `engine.config.js` ([found](https://github.com/mapic/config-domain.example.com/blob/master/engine.config.js) in your config folder). Like so:

```js

"slack": {
    "webhook" : "https://hooks.slack.com/services/UNIQUEVALUE",
    "token": "TOKEN",
    "channel": "my-bot",
    "monitor":"my-monitor",
    "errorChannel": "#my-error-log",
    "botname": "my-bot",
    "icon": "url",
    "baseurl": "https://domain.example.com/"
},
```
3. That's it. You might have to ensure the #channels and bots listed above exists.