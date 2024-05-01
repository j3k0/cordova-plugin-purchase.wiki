# Introduction

The [Test Adapter](../blob/v13/api/classes/CdvPurchase.Test.Adapter.md) provides a mock payment platform so you can test your implementation without interacting with any specific platform.

It provides some [test products](../blob/v13/api/modules/CdvPurchase.Test.md#test_products) that you can register and buy using `store.order()`.

It also process (fake) payment requests, using `store.requestPayment()`.

# Using the Test Adapter

* At initialization, add [Platform.TEST]()
* At registration, register one of the test products.
* Use the test products as a regular product.

# Next

Those tutorials make use of the test adapter:
* [Tutorial: First Steps](https://github.com/j3k0/cordova-plugin-purchase/wiki/v13-tutorials:-First-Steps-with-the-Test-Adapter)
* [Tutorial: Non-Consumable](https://github.com/j3k0/cordova-plugin-purchase/wiki/v13-tutorials:-Unlock-Features-with-a-Non-Consumable)

API documentation:
* [Test Adapter](../blob/v13/api/classes/CdvPurchase.Test.Adapter.md)
* [List of test products](../blob/v13/api/modules/CdvPurchase.Test.md#test_products)