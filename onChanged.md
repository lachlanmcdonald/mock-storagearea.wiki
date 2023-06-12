Chrome's provides the `chrome.storage.onChanged` mechanism to listen to changes to any of the storage area's which the extension has permission to access. **mock-storagearea** provides the same functionality, but first must be initialised.

Pass the active storage area's to the `onChangedFactory` function, i.e.:

```ts
import { onChangedFactory, LocalStorageArea, SyncStorageArea } from '@lachlanmcdonald/mock-storagearea';

const localStorageArea = new LocalStorageArea();
const syncStorageArea = new SyncStorageArea();

const chrome = {
	storage: {
		local: localStorageArea,
		sync: syncStorageArea,
		onChanged: onChangedFactory([ localStorageArea, syncStorageArea ]),
	},
};
```

- Events can be listened to via the regular API, i.e. `chrome.storage.onChanged.addListener()`.
- Callbacks can be removed with: `chrome.storage.onChanged.removeListener()`.

## Notes

- If a value is removed the `newValue` property will be `undefined`. Conversely, if a value is added, the `oldValue` property will be `undefined`.
- `onChangedFactory()` will return an `EventTarget` instance with the additional `addListener()` and `removeListener()` methods. The methods `addEventListener`, `removeEventListener`, `dispatch` and `dispatchEvent` should be ignored, as these do not appear on the Chrome API.