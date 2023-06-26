For the most part, the **mock-storagearea** utilises the same API as Chrome's [StorageArea], with a few notable differences:

# Storage areas

**mock-storagearea** provides the four storage area implementations:

```ts
import { LocalStorageArea } from '@lachlanmcdonald/mock-storagearea';
import { ManagedStorageArea } from '@lachlanmcdonald/mock-storagearea';
import { SessionStorageArea } from '@lachlanmcdonald/mock-storagearea';
import { SyncStorageArea } from '@lachlanmcdonald/mock-storagearea';
```

The only difference between these Storage Area's are the permissions and quotas which are enforced. As these are mocked interfaces, they do not make any assumptions about the _persistence of data_. If you wish to retain the data between executions, you will need to manage reading and writing the state, separately. 

- __LocalStorageArea__ and __SessionStorageArea__ are functionally identical and both implement a quota on the entire storage area.
- __ManagedStorageArea__ is read-only and any attempt to mutate the storage will throw an error.
  - The contents of the __ManagedStorageArea__ can only be specified during initialisation.
  - __ManagedStorageArea__ does not have a quota, and overwriting the quota on the instance will have no effect.
- __SyncStorageArea__ enforces the most quotas on the storage area, including a per-item quota, maximum number of items, and limits on the number of write operations per minute and hour.

## Constructor

Chrome's storage areas are initialised with the extension, based on the extension's permissions, and do not accept any configuration. However, for testing and development purposes, you can override some of the **mock-storagearea** internals during initialisation:

```ts
constructor(payload?: Payload, quotas?: Quotas, serialiser?: SerialiserFunction, deserialiser?: DeserialiserFunction)
```

- **payload**: Populates the store with existing values. The value of the payload parameter should be one that is accepted by the [Map constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/Map), or `null` or `[]` for an empty store. The values within the store must be pre-serialised, see below.
- **quota**: Overwrites the [quota constraints][quota] on the storage. These values are merged on top of the existing default quotas. For that reason, you only need to specify the quotas you wish to change.
- **serialiser**: The function used to [serialise values][serialisation-deserialisation] before being stored in the storage area. If omitted, the [default serialiser](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/utils/serialiser.ts) is used. If a non-default serialiser is used, the [storage size calculations](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Storage-size) may be incorrect.
- **deserialiser**: The function used to [deserialise values][serialisation-deserialisation] values as they are retrieved from the storage area. If omitted, the [default deserialiser](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/utils/serialiser.ts) is used.

The payload must be pre-serialised or you may encounter errors when they are retrieved and deserialised. To serialise a value, use [serialise()](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/utils.ts#L36):

```typescript
import { serialise, LocalStorageArea } from '@lachlanmcdonald/mock-storagearea';

const k = new LocalStorageArea([
  [ 'a', serialise(123) ],
  [ 'b', serialise(123) ],
  [ 'c', serialise(123) ],
]);
```

## Errors & exceptions

Please note that the type of error and message thrown by **mock-storagearea** do not yet conform with the error types and messages thrown within Chrome or other browser environments.

## Members

Storage area's do not have any members. However, for testing and development purposes, the following members are available on the each storage area instance: 

> The internals of these members are included for debugging purposes only and are likely to change change.

- **__unsafeInternalStore**: The internal store, see [Store](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/Store.ts). To export the store, you should use the API: `storageArea.get(null)`
- **__eventTargets**: A internal set of [OnChangedEventTarget](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/OnChangedEventTarget.ts)'s, which are used to handle the `onChanged` events. See: [Listening to changes](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Listening-to-changes).
- **__quotas**: An internal view of the quotas currently set on the storage area and the cache used for enforcing those quotas.
- **__areaName**: The storage area's namespace as it appears in `onChanged` events.

## Default values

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

```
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

# onChanged

To stimulated the behaviour of `chrome.storage.onChanged` and listen for changes to one or more storage areas, use the `onChangedFactory` utility function.

> See: [Listening to changes](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Listening-to-changes)

# Notes

- Calls to `setAccessLevel()` intentionally have no affect.

[StorageArea]: https://developer.chrome.com/docs/extensions/reference/storage/#type-StorageArea
[quota]: https://github.com/lachlanmcdonald/mock-storagearea/wiki/Adjusting-quotas
[serialisation-deserialisation]: https://github.com/lachlanmcdonald/mock-storagearea/wiki/Serialisation-&-deserialisation
