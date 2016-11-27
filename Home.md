# About

Marioneto is a JavaScript library that provides a bi-directional communication channel from a browser-based keyer ([obs-browser](https://github.com/kc5nra/obs-browser), [exacore-cef-plugin](https://github.com/exavideo/exacore-cef-plugin), etc.).

# Features

* **Remote logging** - Marioneto provides a logging utility for JavaScript code running inside the keyer.  Events are sent over WebSockets for collection.
* **Remote procedure call** over WebSockets - Remotely trigger/execute JavaScript functions over WebSockets.
* **Keepalive** and **Watchdog** - Monitor the status of your browser-based keyer remotely.
* **Feature reporting** - Marioneto supports the [callbacks](https://github.com/kc5nra/obs-browser#JS_Bindings)found in the obs-browser plugin.