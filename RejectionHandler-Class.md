# Constructor
```javascript
new KaiLogs.rejections(logger);
```
| Parameter| Type | Description
| ---------| ----------------| -----------
| `logger` | [`class`](https://github.com/TheGuitarleader/KaiLogs/wiki/Logger-Class) | The logger to log [`unhandledRejections`](https://nodejs.org/api/process.html#event-unhandledrejection)

# Methods

### `.handle()`
Handles 'unhandledRejection' events for the current process.

### `.unhandle()`
Removes the handler tied to the 'unhandledRejection' event.