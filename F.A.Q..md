## iOS related

### Products won't load?

 * Do you have a iTunes Paid Apps contract in effect?
 * No pending contracts?
 * In-App Purchases have all fields filled (including screenshots)?
 * Did you wait 24 hours?
 * Using a real device (not a simulator)?
 * No errors in your product ID?
 * Do you wait cordova's "deviceready" event before loading the purchases?

### I created localized descriptions but it keeps returning the English info.

The returned language depends on the App Store you registered.

### ios nsinvalidargument invalid product identifier (null)

Checklist:

 * Are there any missing "Contract for Paid Applications"?
    * You need to have a iOS Paid Apps contract in effect for In App Purchase to work.
