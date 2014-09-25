# Unified Purchase API for Cordova

During the campaign, I was contacted by Mohammad Naghavi who already did already work on the matter of putting together a unified purchase plugin for cordova. The [wiki](https://github.com/mohamnag/InAppBilling/wiki) is a good read, especially the part about [compatibility issues](https://github.com/mohamnag/InAppBilling/wiki/Compatibility%20issues).

### Roadmap

- 1. ~~Merge Android and iOS repositories~~ DONE
- 2. Build unified API in Javascript on top of the native plugins
 - 2a. Consumable
 - 2b. Non-consumable
 - 2c. Auto-renewable subscriptions
 - 2d. Restore purchases
- 3. Cleanup each platform

### Status

The plugin now includes both the Android and iOS files. Both can be used directly, next step is to perform a simple consumable purchase with an unified API.

# Developer guide

## Automated tests

To run the tests, run the following command:

    $ ./test/run.sh

This script will generate a Cordova project for iOS and Android, add the plugin to it, compile for both platforms and check that it worked. Purchasing features need to be tested manually:

On iOS:

 - if your device iOS is logged-in a production iTunes account, log out from device's settings
 - open ./build/platforms/ios/Test.xcodeproj
 - compile and run ON A DEVICE
 - the description of the IAP should appear after a while.
 - click on the price to purchase, confirmation should appear on the console.
 - click restore and check on the console that it also worked.