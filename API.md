For the most part, the **mock-storagearea** utilises the same API as Chrome's [StorageArea] and can be used as such.

# Setup

**mock-storagearea** provides the four factories, one for each Storage Area implementation:

```ts
import { createSessionStorageArea } from '@lmcd/mock-storagearea';
import { createLocalStorageArea } from '@lmcd/mock-storagearea';
import { createSyncStorageArea } from '@lmcd/mock-storagearea';
import { createManagedStorageArea } from '@lmcd/mock-storagearea';

const session = createSessionStorageArea();
const local = createLocalStorageArea();
const managed = createManagedStorageArea();
const sync = createSyncStorageArea();
```
The only difference between these _Storage Area's_ are the permissions and quotas which are enforced.

- Storage Areas created with `createSessionStorageArea()` and `createLocalStorageArea()` are functionally identical and both include quotes.
- Storage Areas created with `createSyncStorageArea()` will enforce the most restrictive quotas; including a per-item quota, maximum number of items, and limits on the number of write operations per minute and hour.
- Storage Areas created with `createManagedStorageArea()` are read-only and any attempt to mutate the storage will throw an error. As such, the contents of this Storage Area must be specified during initialisation and quotas have no effect.

> [!IMPORTANT]
> As these are mocked interfaces, they do not make any assumptions about the persistence of data. You will need to manage reading and writing the state if you wish to retain the data between uses.
 
> [!NOTE]
> Storage Areas are not class instances, and cannot be extended.

## createStorageArea

The above factories all utilise `createStorageArea()`, which can be used to create your own a generic Storage Area if so desired. By default, this will have unlimited quota and no other restrictions.

```ts
import { createStorageArea } from '@lmcd/mock-storagearea';

const area = createStorageArea();
```

## Pre-populating data and setting quotas

Chrome's Storage Area are initialised with the extension, based on the extension's permissions, and do not accept any configuration. However, for testing and development purposes, you can override some of the **mock-storagearea** internals during initialisation:

```ts
       createStorageArea(initialStore?: Store | null, quotas?: Partial<Quotas>)
createSessionStorageArea(initialStore?: Store | null, quotas?: Partial<Quotas>)
  createLocalStorageArea(initialStore?: Store | null, quotas?: Partial<Quotas>)
   createSyncStorageArea(initialStore?: Store | null, quotas?: Partial<Quotas>)
createManagedStorageArea(initialStore?: Store | null, quotas?: Partial<Quotas>)
```

- `initialStore`: Specifies the initial store to use. If `null`, an empty store will be created. The provided value must be an instance of [Store](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/Store.ts).
- `quota`: Overwrites the [quota constraints][quota] on the storage. These values are merged on top of the existing default quotas. For that reason, you only need to specify the quotas you wish to change. See: [Adjusting quotas](Adjusting-quotas). 

### Pre-populating data

```ts
import { serialise, Store, createLocalStorageArea } from '@lmcd/mock-storagearea';

// Specify a pre-populated store.
const store = new Store([
  [ 'a', serialise(123) ],
  [ 'b', serialise(123) ],
  [ 'c', serialise(123) ],
]);

const local = createLocalStorageArea(store);
```

### Adjusting quotas.

See: [Adjusting quotas](Adjusting-quotas). 

# Store

A __Store__ is the internal storage of the Storage Area. As the internal storage is not defined, this implementation is specific to __mock-storagearea__ and may change in the future.

## Constructor

```typescript
constructor(payload?: Iterable<any>,
            serialiser?: SerialiserFunction,
            deserialiser?: DeserialiserFunction)
```

- `payload`: Values used to pre-populate the __Store__. Any iterable accepted by [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) can be used. Values must be serialised or you may encounter errors when they are deserialised. To serialise a value, use [serialise()][serialise].
- `serialiser`: The function used to [serialise values][serialisation-deserialisation] before being stored in the storage area. If omitted, the [default serialiser][serialise] is used. If a non-default serialiser is used, the [storage size calculations](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Storage-size) may be incorrect.
- `deserialiser`: The function used to [deserialise values][serialisation-deserialisation] values as they are retrieved from the storage area. If omitted, the [default deserialiser][serialise] is used.

```typescript
import { Store, serialise } from '@lmcd/mock-storagearea';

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

# Notes

- __Exceptions:__ The type of exceptions thrown by **mock-storagearea** will match the [Chrome API's][StorageArea], but the messages will vary between versions. Do not rely on the message to inspect the value of an error.
- __setAccessLevel:__ Calls to `setAccessLevel()` intentionally have no affect.


[serialise]: https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/utils/serialiser.ts
[StorageArea]: https://developer.chrome.com/docs/extensions/reference/storage/#type-StorageArea
[quota]: https://github.com/lachlanmcdonald/mock-storagearea/wiki/Adjusting-quotas
[serialisation-deserialisation]: https://github.com/lachlanmcdonald/mock-storagearea/wiki/Serialisation-&-deserialisation
