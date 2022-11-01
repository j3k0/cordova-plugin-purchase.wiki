Version 13 of the plugin introduces breaking changes. Let see what has changed and how to update an existing code.

### Global `store` object is now `CdvPurchase.store`

The plugin used to export the `store` object globally, in `window.store`. Some users complained that this interferes with other libraries. The global object is now in `CdvPurchase.store`.

If you wish to minimize changes to your code, you can chose to export it globally by doing `window.store = window.CdvPurchase.store`.

### `store.refresh()` is now `store.initialize()` and more

The `store.refresh()` method had 3 different purposes:

1. initialize the plugin
2. refresh product prices and status of purchases
3. restore purchases (on iOS)

The plugin now has one method for each of those purposes:

1. Use `store.initialize()` at initialization.
2. Use `store.update()` to refresh product prices and status of purchases.
3. Use `store.restorePurchases()` to restore purchases.

### `store.register()` now requires a `platform` field

The plugin can now interacts with multiple payment platforms. As such, it needs to know which platform the registered products are related to.

- Before: `store.register([{ id, type }])`
- After: `store.register([{id, type, platform }])`

The value for `platform` has to be one from the enumeration [CdvPurchase.Platform](../../api/enums/CdvPurchase.Platform.md).