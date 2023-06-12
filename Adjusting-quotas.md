Normally, quotas are defined by the browser and not configurable by the extension. However, for testing purposes, the quota constraints can be overwritten during initialisation:

```ts
const syncStorageArea = new SyncStorageArea(null, {
	MAX_ITEMS: 100,
});
```

> For default quotas, see [Constants.ts](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/Constants.ts)

#### Notes:

- Quotas are only enforced on operations which modify the _Storage Area_, such as `set()`, `clear()` or `remove()`. As such, it is possible to initialise a _Storage Area_ with an initial payload which already exceeds one or more quotas. Doing so will not throw an exception.
- When an operation would exceed multiple quotas, only the first quota to be exceeded will throw an exception. In this case, there is no priority to which exception is thrown first.
- Time-based quotas are set to the local timezone.
- `MAX_SUSTAINED_WRITE_OPERATIONS_PER_MINUTE` has no affect but included for completeness.
- To disable a quota, set its value to `Infinity`
- Quotes can be applied to any Storage Area, but logically you should only set a quota on a Storage Area which would normally have that quota.
