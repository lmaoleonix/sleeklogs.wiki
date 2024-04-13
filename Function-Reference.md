# Function Reference for SleekLog

This page provides detailed information about each function available in the SleekLog library.

## Constructor

### `SleekLog(options)`

Create a new SleekLog instance.

**Parameters:**
- `options` (Object): Configuration options for the logger. Includes:
  - `enableColors` (boolean): Whether to enable color output.
  - `logFilePath` (string): Path to the log file.
  - `enableFileLogging` (boolean): Whether to log messages to a file.

**Example:**
```javascript
const logger = new SleekLog({
    enableFileLogging: true,
    logFilePath: 'application.log',
    enableColors: true
});
```

## Logging Functions
```javascript
log(level, message)
```
Log a message at a specific level.

**Parameters:**

- `level` (string): The log level (info, warn, error, success).
- `message` (string): The message to log.

**Example:**

```javascript
logger.log('info', 'This is an informational message.');
logError(message, error)
```
Log an error message with a stack trace.

**Parameters:**

- `message` (string): The error message.
- `error` (Error): The error object to log.

**Example:**

```javascript
logger.logError('An unexpected error occurred', new Error('Something went wrong'));
```

## Utility Functions

```javascript
drawBar(label, value, maxValue, width, labelColor, barColor)
```
Draw an ASCII bar chart in the console.

**Parameters:**

- `label` (string): The label for the bar chart.
- `value` (number): The current value to represent.
- `maxValue` (number): The maximum possible value.
- `width` (number): The width of the bar chart in characters.
- `labelColor` (string): Color code for the label.
- `barColor` (string): Color code for the bar.

**Example:**

```javascript
logger.drawBar('CPU Usage', 75, 100, 50);
```