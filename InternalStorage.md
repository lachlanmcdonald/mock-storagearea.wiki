As **mock-storagearea** is a implementation of Chrome's [extension storage interface](https://developer.chrome.com/docs/extensions/reference/storage/), it is not prescriptive about how that data is stored or persisted. As of version 0.3.0, you can provide your own interface for storage, allowing you to manage initialisation and retention how you see fit.

By default, **mock-storagearea** utilises a simple store using a `Map`, [MapStore](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/MapStore.ts), but can be used with any object which implements [InternalStore](https://github.com/lachlanmcdonald/mock-storagearea/blob/837e5eec91abc017bfac9d734d55b5a1932aa83a/src/Types.ts#L57-L70).

**Notes**

* If you implement `InternalStore`, you must must match [storage size calculations](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Storage-size) and [serialisation/deserialisation](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Serialisation-&-deserialisation) behaviours for consistency with the browser environment.
* `sizeInBytes()` and `totalBytes()` may seem redundant but are necessary for detecting quota limits.
