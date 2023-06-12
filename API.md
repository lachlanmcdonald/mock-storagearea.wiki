For the most part, the **mock-storagearea** utilises the same API as Chrome's [StorageArea], with a few notable differences:

# Storage areas

**mock-storagearea** provides the four storage area implementations:

```ts
import { LocalStorageArea } from '@lachlanmcdonald/mock-storagearea';
import { ManagedStorageArea } from '@lachlanmcdonald/mock-storagearea';
import { SessionStorageArea } from '@lachlanmcdonald/mock-storagearea';
import { SyncStorageArea } from '@lachlanmcdonald/mock-storagearea';
````

### Notes

- __LocalStorageArea__ and __SessionStorageArea__ are functionally identical and both implement a quota on the entire storage area.
- __ManagedStorageArea__ is read-only and attempt to mutate the storage will throw an error. The contents of the __ManagedStorageArea__ can only be specified during initialisation. __ManagedStorageArea__ does not have a quota, and overwriting the quota on the instance will have no effect.
- __SyncStorageArea__ enforces the most quotas on the storage area, including a per-item quota, maximum number of items, and limits on the number of write operations per minute and hour.

## Members

Storage area's do not have any members. However, for testing and development purposes, the following members are available on the each storage area instance: 

- **__unsafeInternalStore**: The internal store, see [Store.ts](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/Store.ts). The internals of this member may change and should not be written or read directly and is only included for debugging. To export the store, you should use the API: `storageArea.get(null)`
- **__eventTargets**: A internal set of [OnChangedEventTarget.ts](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/OnChangedEventTarget.ts), which are used to handle the `onChanged` events. The internals of this member may change and should not be written or read directly and is only included for debugging. See [onChanged]().
- **__quotas**: An internal view of the quotas currently set on the storage area, and any quota cache's used for enforcing those quotas.
## Constructor

Chrome's storage area are initialised with the extension and accept no configuration. However, for testing and development purposes, you can override some of the **mock-storagearea** internals during initialisation:

```ts
constructor(payload?: Payload, quotas?: Quotas, serialiser?: SerialiserFunction, deserialiser?: DeserialiserFunction)
```

- **payload**: Populates the store with existing values. The value of the payload parameter should be one that is accepted by the [Map constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/Map), or `null` or `[]` for an empty store.
- **quota**: Overwrites the [quota constraints][quota] on the storage. The default quotas are set based on the storage area type.
- **serialiser**: The function used to [serialise values][serialisation-deserialisation] before being stored in the storage area. If omitted, the [default serialiser](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/utils.ts#L36) is used. If a non-default serialiser is used, the [storage size calculations](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Storage-size) may be incorrect.
- **deserialiser**: The function used to [deserialise values][serialisation-deserialisation] values as they are retrieved from the storage area. If omitted, the [default deserialiser](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/utils.ts#L94) is used.

[StorageArea]: https://developer.chrome.com/docs/extensions/reference/storage/#type-StorageArea
[quota]: https://github.com/lachlanmcdonald/mock-storagearea/wiki/Adjusting-quotas
[serialisation-deserialisation]: https://github.com/lachlanmcdonald/mock-storagearea/wiki/Serialisation-&-deserialisation