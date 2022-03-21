# `KaiLogs.Logger` Class

### `.debug(message)`
Prints to the console and logs as "DEBUG".
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | `string` | The message to be logged

Example:
```javascript
logger.debug('this is a debug');
```

### `.delete(path)`
Deletes a file.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `path` | `string` | The path to the file to be deleted

Example:
```javascript
logger.delete('./logs/latest.log');
```

### `.error(error)`
Prints to the console and logs as "ERROR".
| Parameter| Type | Description
| ---------| ----------------| -----------
| `error` | `Error` | The error to be logged
| `error` | `string` | The error to be logged

Example:
```javascript
logger.error('this is a error');
```

### `.info(message)`
Prints to the console and logs as "INFO".
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | `string` | The message to be logged

Example:
```javascript
logger.info('hello world');
```

### `.log(message, type, where?)`
Custom formating for logging.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | `string` | The message to be logged
| `type` | `string` | The type of logging level
| `where` optional | `string` | The location of function

Example:
```javascript
logger.log('hello world', 'INFO', 'documentation');
```

### `.message(channel, user, message)`
Logs Discord messages. Can be used for other types of message logging, but intended for Discord.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `channel` | `string` | The channel where the message was sent
| `user` | `string` | The author of the message
| `message` | `string` | The message to be logged

Example:
```javascript
logger.log(channel.name, message.author.username, message.content);
```

### `.save(name?)`
Saves a log file.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `name` optional | `string` | The name of the file. Saves as `Name-YYYY-MM-DD`

Example:
```javascript
logger.save();
logger.save('Saved');
```

### `.warn(message)`
Prints to the console and logs as "WARN".
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | `string` | The message to be logged

Example:
```javascript
logger.warn('this is a warning');
```

### `.write(message)`
Write to the console in a log format and DOES NOT log.
| Parameter| Type | Description
| ---------| ----------------| -----------
| `message` | `string` | The message to be logged

Example:
```javascript
logger.write('this is not logged');
```