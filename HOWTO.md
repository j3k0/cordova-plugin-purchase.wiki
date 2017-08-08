# Install the Plugin on Cordova

```sh
cordova plugin add cc.fovea.cordova.purchase
```

If you need android support, you'll also have to specify the billing key at this step.

```sh
cordova plugin add cc.fovea.cordova.purchase --variable BILLING_KEY="MIIB...AQAB"
```

Check [here](#add-android-billing-key) for details on how to retrieve the billing key (or public key).

# Setup your Application

 * [Setup iOS Applications](#setup-ios-applications)
 * [Setup Android Applications](#setup-android-applications).

# Create New Products

See [Create New Products on iOS](#create-new-products-on-ios) and [Create New Products on Android](#create-new-products-on-android).

# Setup iOS Applications

* [Create an Application](#create-ios-applications)
* [Create Products](#create-new-products-on-ios)
* [Create Sandbox Users](#create-ios-sandbox-users)

# Create iOS Applications

<h4>App ID</h4>
The first step is to create an <b>App ID</b>, if you didn't already did so. Log onto your <a href="http://developer.apple.com/iphone/manage/bundles/index.action" target="_blank">iOS developer account</a>, select the <em>Identifiers</em> options, and click the <em>Plus</em> (+) button. Here I chose <em>cc.fovea.inapptutorial</em> as my Bundle Identifier.  Note this should match your project's .plist Bundle ID.

<a href="http://fovea.cc/blog/wp-content/uploads/2013/06/app-id1.jpg"><img class="aligncenter size-medium wp-image-45" alt="Create Application ID" src="http://fovea.cc/blog/wp-content/uploads/2013/06/app-id1-300x117.jpg" width="300" height="117" /></a>

Now we'll use this to create a new <b>Application</b> on iTunes Connect.
<h4>iTunes Application</h4>
Log onto <a href="https://itunesconnect.apple.com/" target="_blank">iTunes Connect</a>, click “Manage Your Applications”, and then “Add New App”. Enter in an App Name, SKU number, and the Bundle Identifier you just created. Notice you have to fill every single fields, you can just put placeholders for now and change the informations later.

# Create New Products on iOS

You need your application created. See [Create iOS Applications](#create-ios-applications).

Then enter the "Manage In App Purchase" section of iTunes Connect, for this Application.

<a href="http://fovea.cc/blog/wp-content/uploads/2013/06/Screen-Shot-2013-06-07-at-9.47.41-AM.png"><img class="aligncenter size-medium wp-image-48" alt="Manage In App Purchases" src="http://fovea.cc/blog/wp-content/uploads/2013/06/Screen-Shot-2013-06-07-at-9.47.41-AM-300x111.png" width="300" height="111" /></a>

Inside the In-App Purchase Manager, click "Create New", then select the appropriate type of In-App Purchase. "Consumable" and "Non-Consumable" are the most common option. For virtual currencies, you'll select "Consumable". To unlock a feature, you'll pick "Non-Consumable".

Follow the steps, it's pretty straightforward: Name, price, descriptions and so on. The important part is the Product ID, you'll need this in your code!

<a name="create-products-ios-important"></a>**Important**: Don't forget to **add a screenshot** and to set the product to **cleared for sale**.

# Create iOS Sandbox Users

To test your In-App Purchase, you will need a "Sandbox" user account. Enter the "Manage users" section of iTunes connect to create one (or more).

Note that if you mistakenly use your test-user-account credentials to log in to a production environment on your test device (instead of in to your test environment), your account credentials become invalid and cannot be used as a test account again. If a test user have mysteriously stopped working, try creating a new Sandbox user.

# Test iOS Applications

* Configure your products properly (see [here](#create-new-products-on-ios) and [here](#create-products-ios-important))
* Use a test user (see [here](#create-ios-sandbox-users))
* From your real device, logout from iTunes (from the device settings).
* Run your application in debug mode, on an actual device.

## Note concerning iOS subscriptions

When testing auto-renewable in-app purchase subscriptions in the sandbox environment, the duration times will be compressed to allow for more streamlined testing. Additionally, a sandbox subscription will only auto-renew a maximum of 6 times. After the subscription has auto-renewed 6 times, it will no longer renew in the sandbox. The compressed duration times are as follows:
```
   Actual duration      Sandbox duration
   1 week               3 minutes 
   1 month              5 minutes
   2 months             10 minutes 
   3 months             15 minutes 
   6 months             30 minutes 
   1 year               1 hour
```

# Setup Android Applications

* [Create an Application](#create-android-applications)
* [Add the Billing (License) Key](#add-android-billing-key)
* [Create Products](#create-new-products-on-android)
* Wait 6-8 hours
* [Test](#test-android-applications)

# Create Android Applications

Recently you can test IAP on PlayStore only if your app is already published. If you don't want to make it available before testing, you can publish it in alpha (recommended) or beta state instead of production.

* Create a release APK of your app and sign it.
* Create a new application in the Developer Console.
* Upload your APK.
* Enter the app description, logo, etc. then click on save.

# Add Android Billing Key

Your license key for in-app billing should be added manually to your project. This key is found in `Services and API` in the Google Play Developer Console.

The license key is set during installation:

```sh
cordova plugin add cc.fovea.cordova.purchase --variable BILLING_KEY="MIIB...AQAB"
```

Replace `MIIB...AQAB` with your own android license key.

To change it, remove the plugin and add it back with the new key.

# Create New Products on Android

 - Add in-app purchases items from the Developer Console
 - Activate them
   - No need to publish the app.

Purchase types:

 - for consumable, non consumable and non-renewing subscriptions choose "managed".
 - for free and paid subscriptions, choose "subscriptions".

# Test Android Applications

* Install the **signed app** on your test device in **release mode**.
* Read carefully the Google testing guide to learn how to test your app: https://developer.android.com/google/play/billing/billing_testing.html

The Google Account on the test device should not be the same as the developer account.

You can test purchase with no charge by adding google test account in your developer console -> 'Settings -> gmail accounts with testing access".

![](http://fovea.cc/files/purchase/android-test-user.png)

It's easier to be done with an alpha published app. You add users to a google group then send a link and they sign up on their own.

To test locally, install the same **same** release signed app on a device which is logged into play store using a test account. If you use the debug build, you can do some actions, however you will not be able to buy the product.

Sometimes, publishing the app (for a short period) on Google Play proved to be the only way to make testing IAP work.

# Debug an Android Release Build

- Upload the build to Alpha/Beta channel of google play
- Open the cordova project in Android Studio
- Add the following to your application node in the android manifest : android:debuggable="true"
- Build a new APK using Android Studio
- Deploy to your usb device using ADB install command adb -d install /path/to/release.apk
- It loaded the release app on the physical device and you are still able to inspect the app via chrome.
