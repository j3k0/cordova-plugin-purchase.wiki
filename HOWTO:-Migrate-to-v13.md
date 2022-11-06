Version 13 of the plugin introduces breaking changes. Let see what has changed and how to update an existing code.

## Global `store` object is now `CdvPurchase.store`

The plugin used to export the `store` object globally, in `window.store`. Some users complained that this interferes with other libraries. The global object is now in [CdvPurchase.store](../blob/v13/api/modules/CdvPurchase.md#store).

If you wish to minimize changes to your code, you can chose to export it globally by doing `window.store = window.CdvPurchase.store`. Typescript will have to add the type definition: `declare interface Window { store: CdvPurchase.Store; }`.

Every time you see `store` mentioned below, this refers to `CdvPurchase.store`.

## store.refresh() is now store.initialize() (and co.)

The `store.refresh()` method had 3 different purposes:

1. initialize the plugin
2. refresh product prices and status of purchases
3. restore purchases (on iOS)

The plugin now has one method for each of those purposes:

1. use `store.initialize()` at initialization
2. use `store.update()` to refresh product prices and status of purchases
3. use `store.restorePurchases()` to restore purchases

## store.register() now requires a platform field

The plugin can now interacts with multiple payment platforms. As such, it needs to know which platform the registered products are related to.

- Before: `store.register([{ id, type }])`
- After: `store.register([{id, type, platform }])`

The value for `platform` has to be one from the enumeration [CdvPurchase.Platform](../blob/v13/api/enums/CdvPurchase.Platform.md).

## Products information has been refactored

The products in the plugin used to include a mix of:

- Metadata information from the store (price, description, ...)
- Purchase information related to the product, as reported by the device.
- Additional information added by the receipt validation server.

Those 3 categories have now been split into 3 different classes of objects:

- [Product](../blob/v13/api/classes/CdvPurchase.Product.md): only metadata from the store - title, offers, pricing, ...
- [Receipt](../blob/v13/api/classes/CdvPurchase.Receipt.md): information about the users' purchases, as reported by the device.
- [VerifiedReceipt](../blob/v13/api/classes/CdvPurchase.VerifiedReceipt.md): information returned by the receipt validation service.

### Product fields

Let's see how the information is now represented:

| Field | Class | Note |
|---|---|---|
| `.id` | Product | Unchanged: `store.get("pid").id` |
| `.type` | Product | Unchanged: `store.get("pid").type` |
| `.title` | Product | Unchanged: `store.get("pid").title` |
| `.description` | Product | Unchanged: `store.get("pid").description` |
| `.alias` |  | Removed: This field doesn't exist anymore |
| `.group` |  | TODO  |
| `.state` | All | `state` is now a function of what is known about the product. More details below this table. |
| `.priceMicros` | Product | See "Offers and Pricing" below this table. `priceMicros` is now in the final pricing period. In simple cases, you can use the shortcut: [product.pricing](../blob/v13/api/classes/CdvPurchase.Product.md#pricing) - `product.pricing.priceMicros` |
| `.price` | Product | Same as above. Simple case: `product.pricing.price` |
| `.currency` | Product | Same as above. Simple case: `product.pricing.currency` |
| `.billingPeriod*` | Product | Same as above. |
| `.introPrice*` | Product | Same as above. The intro price will be the first phase for multi-phase pricing. |
| `.trialPeriod*` | Product | Same as above. |
| `.countryCode` |   | Removed. |
| `.loaded` | Product | If the product is listed in the store when `initialize()` is done, then it's loaded and valid. `store.get("pid")` |
| `.valid` | Product | Same as above |
| `.canPurchase` | Product | Removed |
| `.owned` | VerifiedReceipt | Check the verified receipt: `store.findInVerifiedReceipts(product)` |
| `.deferred` | Receipt | `store.findInLocalReceipts(product).state === TransactionState.PENDING` |
| `.ineligibleForIntroPrice` | VerifiedReceipt | Check that the receipt doesn't include any transaction for the given product |
| `.discounts` | Product | Discounts are now listed as additional offers in `product.offers` |
| `.downloading` |   | Support for downloadable content has been deprecated by Apple and dropped from the plugin |
| `.downloaded` |   | Same as above |
| `.additionalData` |  | Passed when placing an order with `store.order` or `store.requestPayment` |
| `.transaction` | VerifiedReceipt | `store.verifiedReceipts[].nativeTransactions` - Using this directly shouldn't be required. |
| `.expiryDate` | VerifiedReceipt | It's an info you should get from your server. |
| `.lastRenewalDate` | VerifiedReceipt | `store.findInVerifiedReceipts(product).lastRenewalDate` |

### Product state

- `valid` or `invalid` - If `store.get("pid")` returns an entry, it means the product is valid.
- `approved`, `finished` - Can be found if there's a transaction in the local receipt: `store.findInLocalReceipts(product).state`
- `owned` - Used the `product.owned` property.

### Offers and Pricing

A product can now have multiple offers, each offer possibly having multiple pricing phases.

Pricing information is now detailed in an array of `offers` in the product. Each offer can be priced in multiple phases (think: trial, followed by reduced price, followed by final price). So each offer contains a array of [PricingPhase](../blob/v13/api/interfaces/CdvPurchase.PricingPhase.md): `offer.pricingPhases`.

However, as most people like keeping it simple, you probably have a single offer with a single pricing phase for their products. So the plugin provides shortcuts to make the code more bearable:

- `product.pricing` - the sole pricing phase for the offer linked with the product: same as `product.offers[0].pricingPhases[0]`.
- `product.getOffer()` - the offer linked with the product.

See [product.offers](../blob/v13/api/classes/CdvPurchase.Product.md#offers) and [product.offers](../blob/v13/api/classes/CdvPurchase.Product.md#pricing).

An example.

**Before:**
```ts
console.log(`title: ${product.title}`);
if (product.price) {
  console.log(`price: ${product.price} ${product.currency}`);
}
```

**After:**
```ts
console.log(`title: ${product.title}`);
const pricing = product.pricing; // assuming there is a single offer with a single pricing phase
if (pricing) {
  console.log(`price: ${pricing.price} ${pricing.currency}`);
}
```

In the most complex case, a subscription with **multiple offers** and **multiple pricing phases**:
```ts
function renderOffers(product) {
  product.offers.forEach((offer, index) => {
    console.log(` - OFFER #${index + 1}: ` + offer.pricingPhases.map(pricing => {
      return `${pricing.price} (${CdvPurchase.Utils.formatBillingCycleEN(pricing)})`;
    }).join(' THEN '));
  });
}
```

- `CdvPurchase.Utils.formatBillingCycleEN(pricingPhase)` is an utility function that formats the pricing phase's billing cycle to plain English.

## Product events

Events used to be triggered for a product, they now apply to either a product, receipt or transaction.

| Event | Class | Note |
|---|---|---|
| `approved` | Transaction | Called when the transaction is approved |
| `verified` | Receipt | Called when a receipt has been verified |
| `finished` | Transaction | Called when a transaction has been finished |
| `owned` | _N/A_ | This event isn't triggered any more. You should listen for updates to the receipts. A general-case replacement is to check for ownership in `store.when().verified(receipt)`. See the [Product ownership](#product_ownership) section below. |
| `updated` | _deprecated_ | Use `store.when().productUpdated()` or `store.when().receiptUpdated()` |

_You'll notice after reading the next section that the required changes will generally be quite minimal._

## Product methods

Let's see where product's methods are now located:

| Method | Class | Note |
|---|---|---|
| `.verify()` | Transaction | Code is typically unchanged: `store.when().approved(tr => tr.verify())` |
| `.finish()` | Transaction or Receipt | Code is typically unchanged: `store.when().verified(receipt => receipt.finish())` |

## store.order() takes an offer

When placing a purchase, you need to specify which of the product's offer you want to purchase. The `store.order()` method now the offer that you wish to initiate a purchase. For example:

```ts
const offer = product.getOffer("offer-id");
store.order(offer);
```

As an alternative, you can also call `.order()` on the `Offer` object.

```ts
offer.order();
```

## Enumerations

All constants used to be added to the global `window.store` object. The plugin now organize them as dedicated enumerations (which makes code completion way more helpful).

- Product types, like `store.CONSUMABLE`, are now in `CdvPurchase.ProductType`. For example: `CdvPurchase.ProductType.CONSUMABLE`.
- Error codes, like `store.ERR_SETUP`, are now in `CdvPurchase.ErrorCode`. For example: `CdvPurchase.ErrorCode.SETUP`.
- Log levels, lie `store.DEBUG`, are now in `CdvPurchase.LogLevel`. For example: `CdvPurchase.LogLevel.DEBUG`.

Notice that for backward compatibility, those constants are still merged into the `store` object, however it's recommended you switch to that new notation that is less error prone.