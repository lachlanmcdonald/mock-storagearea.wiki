Normally, quotas are defined by the browser and not configurable by the extension. However, for testing purposes, the quota constraints can be overwritten during initialisation:

```ts
const syncStorageArea = createLocalStorageArea(null, {
	MAX_ITEMS: 100,
});
```

- For default quotas, see [Constants.ts](https://github.com/lachlanmcdonald/mock-storagearea/blob/main/src/Constants.ts)
- To disable a quota, set its value to `Infinity`

**Notes**

- Quotas are only enforced on operations which modify the Storage Area (such as `set()`, `clear()` or `remove()`.) Therefore, it is possible to initialise a Storage Area with an payload which exceeds a quota and doing so will not throw an exception.
- When an operation exceeds multiple quotas, the order in which an exception is thrown is undefined.
- Time-based quotas are set to the local timezone.
- `MAX_SUSTAINED_WRITE_OPERATIONS_PER_MINUTE` has no affect but included for completeness.
- Quotes can be applied to any Storage Area, but logically you should only set a quota on a Storage Area which would normally have that quota.
