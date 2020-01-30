Instead of repeating here everything that Apple explains so well on their own website, I recommend you follow their setup guide:

**https://developer.apple.com/support/app-store-connect/**

The below was written a while ago, when Apple's own documentation was too confusing for the average developer. It's not the case anymore: so again, better follow [Apple's AppStore Connect Documentation](https://developer.apple.com/support/app-store-connect/)

Also note that almost everything that applies to iOS also applies to macOS, it's the same Framework and Setup procedure.

# Setup iOS Applications

* [Create an Application](#create-ios-applications)
* [Create Products](#create-new-products-on-ios)
* [Create Sandbox Users](#create-ios-sandbox-users)

## Create iOS Applications

<h4>App ID</h4>
The first step is to create an <b>App ID</b>, if you didn't already did so. Log onto your <a href="http://developer.apple.com/iphone/manage/bundles/index.action" target="_blank">iOS developer account</a>, select the <em>Identifiers</em> options, and click the <em>Plus</em> (+) button. Here I chose <em>cc.fovea.inapptutorial</em> as my Bundle Identifier.  Note this should match your project's .plist Bundle ID.

<a href="http://fovea.cc/blog/wp-content/uploads/2013/06/app-id1.jpg"><img class="aligncenter size-medium wp-image-45" alt="Create Application ID" src="http://fovea.cc/blog/wp-content/uploads/2013/06/app-id1-300x117.jpg" width="300" height="117" /></a>

Now we'll use this to create a new <b>Application</b> on iTunes Connect.
<h4>iTunes Application</h4>
Log onto <a href="https://itunesconnect.apple.com/" target="_blank">iTunes Connect</a>, click “Manage Your Applications”, and then “Add New App”. Enter in an App Name, SKU number, and the Bundle Identifier you just created. Notice you have to fill every single fields, you can just put placeholders for now and change the informations later.

## Create New Products on iOS

You need your application created. See [Create iOS Applications](#create-ios-applications).

Then enter the "Manage In App Purchase" section of iTunes Connect, for this Application.

<a href="http://fovea.cc/blog/wp-content/uploads/2013/06/Screen-Shot-2013-06-07-at-9.47.41-AM.png"><img class="aligncenter size-medium wp-image-48" alt="Manage In App Purchases" src="http://fovea.cc/blog/wp-content/uploads/2013/06/Screen-Shot-2013-06-07-at-9.47.41-AM-300x111.png" width="300" height="111" /></a>

Inside the In-App Purchase Manager, click "Create New", then select the appropriate type of In-App Purchase. "Consumable" and "Non-Consumable" are the most common option. For virtual currencies, you'll select "Consumable". To unlock a feature, you'll pick "Non-Consumable".

Follow the steps, it's pretty straightforward: Name, price, descriptions and so on. The important part is the Product ID, you'll need this in your code!

<a name="create-products-ios-important"></a>**Important**: Don't forget to **add a screenshot** and to set the product to **cleared for sale**.

## Create iOS Sandbox Users

To test your In-App Purchase, you will need a "Sandbox" user account. Enter the "Manage users" section of AppStore Connect to create one (or more).

Note that if you mistakenly use your test-user-account credentials to log in to a production environment on your test device (instead of in to your test environment), your account credentials become invalid and cannot be used as a test account again. If a test user have mysteriously stopped working, try creating a new Sandbox user.

# Test iOS Applications

* Configure your products properly (see [here](#create-new-products-on-ios) and [here](#create-products-ios-important))
* Use a test user (see [here](#create-ios-sandbox-users))
* From your real device, logout from iTunes (from the device settings).
* Run your application in debug mode, on an actual device.
* If this is your first in-app purchase setup, you will likely need to fill out the [Tax Forms and Contacts](https://appstoreconnect.apple.com/agreements/#/) in App Store Connect before the plugin will be able to recognize your products as valid.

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
