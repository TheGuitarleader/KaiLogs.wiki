Logger
extends [EventEmitter](https://nodejs.org/dist/latest/docs/api/events.html#events_class_eventemitter)

The main hub for interacting with KaiLogs, and the starting point for any project.

# Constructor
```javascript
new KaiLogs.logger(directory);
```
| Parameter| Type | Description
| ---------| ----------------| -----------
| `directory` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The directory to store the logs.


# Methods

### `.debug(message)`
Prints to the console and logs as "DEBUG".
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The message to be logged

Example:
```javascript
logger.debug('this is a debug');
```

### `.delete(path)`
Deletes a file.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `path` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The path to the file to be deleted

Example:
```javascript
logger.delete('./logs/latest.log');
```

### `.error(error)`
Prints to the console and logs as "ERROR".
| Parameter| Type | Description
| ---------| ----------------| -----------
| `error` | [`Error`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) | The error to be logged
| `error` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The error to be logged

Example:
```javascript
logger.error('this is a error');
```

### `.info(message)`
Prints to the console and logs as "INFO".
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The message to be logged

Example:
```javascript
logger.info('hello world');
```

### `.log(message, type, where?)`
Custom formating for logging.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The message to be logged
| `type` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The type of logging level
| `where` optional | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The location of function

Example:
```javascript
logger.log('hello world', 'INFO', 'documentation');
```

### `.message(channel, user, message)`
Logs Discord messages. Can be used for other types of message logging, but intended for Discord.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `channel` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The channel where the message was sent
| `user` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The author of the message
| `message` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The message to be logged

Example:
```javascript
logger.log(channel.name, message.author.username, message.content);
```

### `.save(name?)`
Saves a log file.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `name` optional | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The name of the file. Saves as `Name-YYYY-MM-DD`

Example:
```javascript
logger.save();
logger.save('Saved');
```

### `.warn(message)`
Prints to the console and logs as "WARN".
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The message to be logged

Example:
```javascript
logger.warn('this is a warning');
```

### `.write(message)`
Write to the console in a log format and DOES NOT log.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The message to be logged

Example:
```javascript
logger.write('this is not logged');
```

# Events

### `debug`
Emitted when `.debug()` is called.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `debug` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The debug info.

### `error`
Emitted when `.error()` is called, when `ExceptionHandler.handle()` catches a [`uncaughtException`](https://nodejs.org/api/process.html#event-uncaughtexception) or when `RejectionHandler.handle()` catches a [`unhandledRejection`](https://nodejs.org/api/process.html#event-unhandledrejection)
| Parameter| Type | Description
| ---------| ----------------| -----------
| `error` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The error message [stack](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/stack).

### `info`
Emitted when `.info()` is called.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `info` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The message info.

### `log`
Emitted when `.log()` is called.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The logging info.

### `warn`
Emitted when `.warn()` is called.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | The warning info.