# Wild-Plugins - A Plugins Handler for Wildduck and Zone-MTA
> wild-plugins

Plugins Handler for Wildduck and Zone-MTA


import in your code as:
```js
const PluginHandler = require('wild-plugins');
```

## Plugin contexts

The handler loads a plugin only in the processes whose `context` its `enabled` option allows:

-   a false value, an empty array, or the plugin set to `false`, disables it;
-   a context name, such as `'receiver'`, `'sender'` or `'main'`, loads it in that context only;
-   an array of context names loads it in each of them;
-   `true` or `'*'` loads it in every context, and so does setting the plugin itself to `true` instead of an options object.

```js
plugins: {
    'core/example': { enabled: ['receiver', 'main'] },
    'core/other': true
}
```

## Readiness

A plugin reports whether a part of it can do its work with `app.setReady(name, ready, reason)`. The host decides what to do with it: it sets `handler.readiness` to a function that receives each call, and without one the calls are ignored. Use a name unique to the plugin, and report it again whenever the state changes. Reporting is optional: a plugin that never reports is simply left out.

```js
app.setReady('example-backend', false, 'backend unreachable');
// later
app.setReady('example-backend', true);
```

## License

Wild-Plugins is licensed under the [European Union Public License 1.2](https://joinup.ec.europa.eu/collection/eupl/eupl-text-eupl-12) or later.

> Wild-Plugins is part of the Zone Mail Suite (ZMS). Suite of programs and modules for an efficient, fast and modern email server.

Copyright (c) 2025 Zone Media OÜ
