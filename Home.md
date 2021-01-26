# iOS and macOS
 * [Setup](Setup-for-iOS-and-macOS)
 * [Troubleshooting](Troubleshooting-iOS-and-macOS)
 * [Hosted Content](Apple-Hosted-Content)
 * [Resources](Apple-IAP-Resources)

# Android
 * [Setup](Setup-for-Android-Google-Play)
 * [Troubleshooting](Troubleshooting-Android)


# F.A.Q.

### What happens when the device is offline?

The library does offer a simple offline-usage logic. What's in place is as follows.

The owned status of a product is kept in localStorage. It is restored at app startup. When contact with the store is made and product details are loaded, owned status is discarded and the product goes back to either approved or valid (i.e. it need verification or gets back to "ready to buy

### Use with TypeScript

To access the TypeScript types, just `import 'cordova-plugin-purchase'` in the file that requires them.

```ts
import 'cordova-plugin-purchase';
```