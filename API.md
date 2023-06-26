For the most part, the **mock-storagearea** utilises the same API as Chrome's [StorageArea], with a few notable differences:

# Storage Areas

**mock-storagearea** provides the four factories, one for each _Storage Area_ implementation:

```ts
import { SessionStorageArea } from '@lachlanmcdonald/mock-storagearea';
import { LocalStorageArea } from '@lachlanmcdonald/mock-storagearea';
import { SyncStorageArea } from '@lachlanmcdonald/mock-storagearea';
import { ManagedStorageArea } from '@lachlanmcdonald/mock-storagearea';
```

The only difference between these _Storage Area's_ are the permissions and quotas which are enforced. As these are mocked interfaces, they do not make any assumptions about the persistence of data. You will need to manage reading and writing the state if you wish to retain the data between executions. 

- __LocalStorageArea__ and __SessionStorageArea__ are functionally identical and both implement a quota on the entire storage area.
- __ManagedStorageArea__ is read-only and any attempt to mutate the storage will throw an error.
  - The contents of the __ManagedStorageArea__ can only be specified during initialisation.
  - __ManagedStorageArea__ does not have a quota, and overwriting the quota on the instance will have no effect.
- __SyncStorageArea__ enforces the most quotas on the storage area, including a per-item quota, maximum number of items, and limits on the number of write operations per minute and hour.

## Creating stores

Chrome's _Storage Area_ are initialised with the extension, based on the extension's permissions, and do not accept any configuration. However, for testing and development purposes, you can override some of the **mock-storagearea** internals during initialisation:

```ts
StorageAreaFactory(initialStore?: Store | null,
                   testQuotas?: Quotas)
```

- **initialStore**: Specifies the initial store to use. 
  - If `null` or `undefined`, an empty store will be created. Must be an instance of [Store](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/Store.ts).
- **quota**: Overwrites the [quota constraints][quota] on the storage.
  - These values are merged on top of the existing default quotas. For that reason, you only need to specify the quotas you wish to change.

```typescript
import { serialise, Store, LocalStorageArea } from '@lachlanmcdonald/mock-storagearea';

// Specify a pre-populated store.
const store = new Store([
  [ 'a', serialise(123) ],
  [ 'b', serialise(123) ],
  [ 'c', serialise(123) ],
]);
const localStorageArea = LocalStorageArea(store);
```

## Errors & exceptions

Please note that the type of error and message thrown by **mock-storagearea** do not yet conform with the error types and messages thrown within Chrome or other browser environments.

## Members

Storage Area's do not have any members.

## Handling of default values

**mock-storagearea** will attempt to merge default values in the same manner in which Chrome merges defaults, performing a deep-merge of objects where appropriate:

For instance, in Chrome, the following command:

```js
window.chrome.storage.local.set({
  a: {
    b: 123,
    c: { d: 123 },
  },
}, () => {
  window.chrome.storage.local.get({
    a: {
      c: { e: 4567 },
    },
  }, data => {
    console.log(data);
  });
});
```

Will return:

```json
{
  "a": {
    "b": 123,
    "c": {
      "d": 123,
      "e": 4567
    }
  }
}
```

## Notes

- Calls to `setAccessLevel()` intentionally have no affect.

# Store

A __Store__ is the internal storage of the _Storage Area_. As the internal storage is not defined, this implementation is specific to __mock-storagearea__ and may change in the future.

## Constructor

```typescript
constructor(payload?: Iterable<any>,
            serialiser?: SerialiserFunction,
            deserialiser?: DeserialiserFunction)
```

- __payload__: Values used to pre-populate the __Store__.
  - Any iterable accepted by [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) can be used.
  - Values must be serialised or you may encounter errors when they are deserialised. To serialise a value, use [serialise()][serialise]:

- **serialiser**: The function used to [serialise values][serialisation-deserialisation] before being stored in the storage area. 
  - If omitted, the [default serialiser][serialise] is used.
  - If a non-default serialiser is used, the [storage size calculations](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Storage-size) may be incorrect.
- **deserialiser**: The function used to [deserialise values][serialisation-deserialisation] values as they are retrieved from the storage area. 
  - If omitted, the [default deserialiser][serialise] is used.

```typescript
import { Store, serialise } from '@lachlanmcdonald/mock-storagearea';

// Specify a pre-populated store.
const store = new Store([
  [ 'a', serialise(123) ],
  [ 'b', serialise(123) ],
  [ 'c', serialise(123) ],
]);
```

# onChanged

To stimulated the behaviour of `chrome.storage.onChanged` and listen for changes to one or more storage areas, use the `onChangedFactory` utility function.

> See: [Listening to changes](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Listening-to-changes)



[serialise]: https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/utils/serialiser.ts
[StorageArea]: https://developer.chrome.com/docs/extensions/reference/storage/#type-StorageArea
[quota]: https://github.com/lachlanmcdonald/mock-storagearea/wiki/Adjusting-quotas
[serialisation-deserialisation]: https://github.com/lachlanmcdonald/mock-storagearea/wiki/Serialisation-&-deserialisation
