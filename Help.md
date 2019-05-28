# Setup

 * [Setup iOS and macOS Applications](Setup-for-iOS-and-macOS)
 * [Setup Android Applications](Setup-for-Android-Google-Play).

# Troubleshooting

 * [Troubleshooting on Android](Troubleshooting-Android)
 * [Troubleshooting on iOS and macOS](Troubleshooting-iOS-and-macOS)

# F.A.Q.

## General

### What happens when the device is offline?

The library does offer a simple offline-usage logic. What's in place is as follows.

The owned status of a product is kept in localStorage. It is restored at app startup. When contact with the store is made and product details are loaded, owned status is discarded and the product goes back to either approved or valid (i.e. it need verification or gets back to "ready to buy").
