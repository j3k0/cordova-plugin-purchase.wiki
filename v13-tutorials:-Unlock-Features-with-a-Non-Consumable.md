DRAFT!!!

A non-consumable product is a product that can only be purchased once, and the user will then own forever. A good example of that is an in-app purchased used to unlock a feature in the app.

Let's continue from were we were in the [First Steps Tutorial](./v13-tutorials:-First-Steps-with-the-Test-Adapter) and implement a non-consumable purchase.

First, we'll add our test non-consumable product to the call to `CdvPurchase.store.register()`:

```ts
CdvPurchase.store.register([{
  type: CdvPurchase.ProductType.NON_CONSUMABLE,
  id: 'test-non-consumable',
  platform: Platform.TEST,
}]);
```

The we want to change

Then we'll update the `onTransactionApproved()` function to 