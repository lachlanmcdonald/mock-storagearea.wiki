# Serialisation in Chrome

The serialisation behaviour of a [chrome.storage][StorageArea] is often inconsistent with other serialisation techniques (i.e. `JSON.stringify`). __mock-storagearea__ will attempt to replicate the behaviours as observed in Chrome, as defined below:

The following primitives are serialised unchanged:

- Number, including zero
- String, including empty strings
- `true` and `false`
- `null`

The following primitives are serialised unchanged but the values within may change:

- Arrays
- Objects

The following primitives are omitted from storage. When a value of a property in an object, that property is also omitted. However, when in an array, they are serialised as `null`:

- `undefined`
- `BigInt`
- `Infinity`
- `NaN`
- Symbols
- Functions

The following values are converted to an object (even when a primitive representation exists.) For most of these values, information loss will occur. It is assumed that Chrome serialises objects (where `typeof === "object"`) by only storing properties which are returned by [Object.getOwnPropertyNames()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyNames). This being the case, values which are normally serialisable into a primitive using `JSON.stringify` or `valueOf()` are instead serialised into `{}`:

- `Date`
- `RegEx`
- `Set`
- `Map`
- `new String()`
- `new Number()`

Class instances are serialised in the same way as objects (and as such, getters are ignored.)

The following types may throw a [TypeError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypeError) exception:

- [ArrayBuffer] or any type where [ArrayBuffer.isView](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer/isView) returns `true`, such as [TypedArray] or [DataView]

Circular references are omitted (when a property) or replacing with `null` (when in an array.)

# Writing your own serialiser

You can change the serialiser and deserialiser functions on a per storage area basis during [initialisation](https://github.com/lachlanmcdonald/mock-storagearea/wiki/API#storage-areas). This is intended only for testing or handling serialisation/deserialising edge-cases which are not covered above. It should not be used for input sanitisation.

The `SerialiserFunction` and `DeserialiserFunction` have the following signatures:

```ts
export type SerialiseFunction = (value: unknown, parentIsArray?: boolean, parentIsObject?: boolean, seenObjects?: Set<unknown> | null) => string | null;
export type StorageChangeCallback = (changes: Record<string, chrome.storage.StorageChange>, areaName?: string) => void;
```

`SerialiserFunction` accepts a value to serialise, `value`, and a flag as to whether that value is an immediate element of an array (`parentIsArray`) or an immediate property on an object (`parentIsObject`). The `SerialiserFunction` must return either a string or `null`:

- If a string is returned, the property has been successfully serialised, and the value will be stored in the storage area.
- If `null` is returned, the property will be omitted (or otherwise cannot be serialised).

`DeserialiserFunction` accepts a string and returns the original value. The `DeserialiserFunction` should not return a type which cannot be serialised, i.e. `Map`.

`SerialiserFunction` and `DeserialiserFunction` may also throw exceptions, which will reject the underlying operation (such as `set()` or `get()`.) It is best practice to only throw exceptions where the browser would also throw exceptions.

[StorageArea]: https://developer.chrome.com/docs/extensions/reference/storage/
[Map]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
[BigInt]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt
[TypedArray]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray
[ArrayBuffer]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer
[DataView]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView
