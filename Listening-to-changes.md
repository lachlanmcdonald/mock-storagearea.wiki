Chrome provides the `chrome.storage.onChanged` mechanism to listen to changes to any of the storage area's which the extension has permission to access. **mock-storagearea** provides the same functionality, but it first must be initialised.

To do so, pass the active storage areas to the `onChangedFactory` function. You only need to pass storage areas which you are using, but may pass as few or as many as you choose:

```typescript
import { onChangedFactory, createLocalStorageArea, createSyncStorageArea } from '@lmcd/mock-storagearea';

const local = new createLocalStorageArea();
const sync = new createSyncStorageArea();

const chrome = {
	storage: {
		local,
		sync,
		onChanged: onChangedFactory([ local, sync ]),
	},
};
```

Then to listen for change events:

```typescript
const callback = (changes: object, namespace: string) => {
	// ...
}

chrome.storage.onChanged.addListener(callback);
```

As per the [Chrome documentation](https://developer.chrome.com/docs/extensions/reference/storage/#event-onChanged), changes will be of the type:

```typescript
type Changes = {
	[key: string]: {
		oldValue: any,
		newValue: any,
	}
}
```

- When a value is added, `oldValue` will be `undefiend`.
- When a value is removed, `newValue` will be `undefined`.

Callbacks can be removed with:

```typescript
chrome.storage.onChanged.removeListener(callback);
```

## Notes

- `onChangedFactory()` will return an `EventTarget` instance with the additional `addListener` and `removeListener` methods. The similar sounding `addEventListener`, `removeEventListener`, `dispatch` and `dispatchEvent` should be ignored, as these do not appear on the Chrome API.
