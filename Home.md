KaiLogs is a simple yet efficient logging framework for JS applications. Its intended for use with Discord applications but it can be used for other projects.

# Install
Requires Node.js v16 or newer.
```javascript
npm i kailogs
```
Require the module.
```javascript
const KaiLogs = require('kailogs');
```

# Classes
### [ExceptionHandler](https://github.com/TheGuitarleader/KaiLogs/wiki/ExceptionHandler-Class)
Class for handling 'uncaughtException' events.

### [Logger](https://github.com/TheGuitarleader/KaiLogs/wiki/Logger-Class)
extends [EventEmitter](https://nodejs.org/dist/latest/docs/api/events.html#events_class_eventemitter)

The main hub for interacting with KaiLogs, and the starting point for any project.

### [RejectionHandler](https://github.com/TheGuitarleader/KaiLogs/wiki/RejectionHandler-Class)
Class for handling 'uncaughtRejection' events.

# Properties
### `.version`
The current version of KaiLogs.

