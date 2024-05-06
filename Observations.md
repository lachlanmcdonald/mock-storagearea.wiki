> Instead of maintaining two separate namespaces, Manifest Version 3, in an attempt to offer backwards compatibility with earlier specifications, has merged and overloaded the existing API to support both modern and legacy features. The result is a single confused API specification which complicates tooling and integration.

The following observations have been made during the development of this library:

- V3 allows both the use of callbacks and promises, and will return a promise if the callback was not provided, or void if a callback was provided. As a result, some methods allow optional arguments followed by mandatory arguments, which greatly complicates argument handling. This complication is also reflected in [@types/chrome](https://www.npmjs.com/package/@types/chrome) and may lead to some unhelpful TypeScript suggestions.

- Operations which exceed a quota do not throw from the function which triggered it. Instead, they will either reject the promise or be stored as `chrome.runtime.lastError`, depending on how the function was invoked.

- If a promise is not used, `chrome.runtime.lastError` must be read by the callback function or Chrome will throw another exception complaining that the error was unhandled.
