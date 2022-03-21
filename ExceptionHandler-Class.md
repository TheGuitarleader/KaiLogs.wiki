# Constructor
```javascript
new KaiLogs.exceptions(logger);
```
| Parameter| Type | Description
| ---------| ----------------| -----------
| `logger` | [`class`](https://github.com/TheGuitarleader/KaiLogs/wiki/Logger-Class) | The logger to log [`uncaughtExceptions`](https://nodejs.org/api/process.html#event-uncaughtexception) or [`unhandledRejections`](https://nodejs.org/api/process.html#event-unhandledrejection)

# Methods

### `.handle()`
Handles 'uncaughtException' events for the current process.

### `.unhandle()`
Removes the handler tied to the 'uncaughtException' event.