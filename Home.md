# About

Marioneto is a JavaScript library that provides a bi-directional communication channel from a browser-based keyer ([obs-browser](https://github.com/kc5nra/obs-browser), [exacore-cef-plugin](https://github.com/exavideo/exacore-cef-plugin), etc.) or other headless web browsers.

## Mission Statement

Marioneto seeks to delight and assist developers targeting headless web browsers.

Marioneto provides alternative functionality (logging, messaging, operational support) for JavaScript code running in a headless web browser, where access to basic functionality found in a traditional web browser (browser console log, user input, etc.) is non-existent.


# Features

* **Remote logging** - Marioneto provides a logging utility for JavaScript code running inside the keyer.  Events are sent over WebSockets for collection.
* **Remote procedure call** over WebSockets - Marioneto provides an API for JavaScript code running inside the keyer to receive notifications/events over WebSockets.
* **Keepalive** and **Watchdog** - Monitor the status of your browser-based keyer remotely.
* **Feature reporting** - Marioneto supports the [callbacks](https://github.com/kc5nra/obs-browser#JS_Bindings) found in the obs-browser plugin.