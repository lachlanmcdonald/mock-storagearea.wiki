# Serialisation in Chrome

The serialisation behaviour of a [chrome.storage][StorageArea] is often inconsistent with other serialisation techniques (i.e. `JSON.stringify`) or when compared to the available documentation.

__mock-storagearea__ will attempt to replicate the behaviours as observed in Chrome, as defined below:

| Type | Stored directly | An an array element | As an object property | Notes |
| ----- | ----- | ----- | ----- | ----- |
| Number | As-is | As-is | As-is | Negative zero is not retained. |
| Strings | As-is | As-is | As-is | |
| Booleans | As-is | As-is | As-is | |
| Null | As-is | As-is | As-is | |
| Arrays | As-is | As-is | As-is | Each element in the array is serialised based on the _"An an array element"_ column. |
| Objects | As-is | As-is | As-is | Each property in the object is serialised based on the _"As an object property"_ column. See notes below. |
| Infinity | Omitted | `null` | `null` | |
| NaN | Omitted | `null` | `null` | |
| Symbol | Omitted | `null` | `null` | |
| Undefined | Omitted | `null` | `null` | |
| Functions | Omitted | `null` | Omitted | |

#### Notes

It is assumed that Chrome serialises objects (where `typeof === "object"`) by only storing properties which are returned by [Object.getOwnPropertyNames](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyNames). This being the case, values which are normally serialisable into a primitive using `JSON.stringify` or `valueOf()` are instead serialised into `{}`.

Therefore, the following formats cannot be meaningfully serialised:

- Date
- Regular Expressions
- Map
- Set
- Error

Class instances are serialised in the same way as objects (and as such, getters are ignored.)

The following types will throw a [TypeError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypeError) exception:

- [BigInt]
- [ArrayBuffer] or any type where [ArrayBuffer.isView](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer/isView) returns `true`, such as [TypedArray] or [DataView]

# Writing your own serialiser

You can change the serialiser and deserialiser functions on a per storage area basis during [initialisation](https://github.com/lachlanmcdonald/mock-storagearea/wiki/API#storage-areas).

The `SerialiserFunction` and `DeserialiserFunction` have the following signature:

```ts
type SerialiserFunction = (value: unknown, parentIsArray?: boolean, parentIsObject?: boolean) => string | null
type DeserialiserFunction = (value: string) => any
```

`SerialiserFunction` accepts a value to serialise, `value`, and a flag as to whether that value is an immediate element of an array (`parentIsArray`) or an immediate property on an object (`parentIsObject`). The `SerialiserFunction` must return either a string or `null`:

- If a string is returned, the property has been successfully serialised, and the value will be stored in the storage area.
- If `null` is returned, the property will be omitted (or otherwise cannot be serialised).

`DeserialiserFunction` accepts a string and returns the original value. The `DeserialiserFunction` should not return a type which cannot be `SerialiserFunction`, i.e. `Map`.

`SerialiserFunction` and `DeserialiserFunction` may also throw exceptions, which will reject the underlying operation (such as `set()` or `get()`). It is best practice to only throw exceptions where the browser would also throw exceptions. Input sanitisation should not be handled from within `SerialiserFunction` and `DeserialiserFunction`, as these cannot be overwritten within a Chrome extension.

[StorageArea]: https://developer.chrome.com/docs/extensions/reference/storage/
[Map]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
[BigInt]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt
[TypedArray]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray
[ArrayBuffer]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer
[DataView]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView
