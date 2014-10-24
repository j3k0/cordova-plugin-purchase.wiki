# Install the plugin

```sh
cordova plugin add https://github.com/j3k0/cordova-plugin-purchase.git
```

## on Android

* Create a release apk of your app and sign it.
* Create a new application in the Developer Console.
* Upload your apk
* Enter the app description, logo, etc. then click on save
* Add in-app purchases items from the Developer Console (activate them but do not publish the app)
* Click on Services and APIs to get your public license key
* Create res/values/billing_key.xml, and add your public key as follows:
```
<?xml version='1.0' encoding='utf-8'?>
<resources>
    <string name="billing_key">MIIBIjANBgk...AQAB</string>
</resources>
```
* Wait 6-8 hours
* Install the signed app on your test device in release mode. The Google Account on the test device should not be the same as the developer account).
* Read carefully the Google testing guide to learn how to test your app : http://developer.android.com/guide/google/play/billing/billing_testing.html

You can test purchase with no charge by adding google test account in your developer console -> 'Settings -> gmail accounts with testing access".

## on iOS

You'll have to:

* <b>Create an App ID</b>
  * from your iOS Developer Interface
* <b>Create an Application</b>
  * from iTunes Connect
* <b>Define your In-App Purchases</b>
  * also from iTunes Connect

<h4>App ID</h4>
The first step is to create an <b>App ID</b>, if you didn't already did so. Log onto your <a href="http://developer.apple.com/iphone/manage/bundles/index.action" target="_blank">iOS developer account</a>, select the <em>Identifiers</em> options, and click the <em>Plus</em> (+) button. Here I chose <em>cc.fovea.inapptutorial</em> as my Bundle Identifier.

<a href="http://fovea.cc/blog/wp-content/uploads/2013/06/app-id1.jpg"><img class="aligncenter size-medium wp-image-45" alt="Create Application ID" src="http://fovea.cc/blog/wp-content/uploads/2013/06/app-id1-300x117.jpg" width="300" height="117" /></a>

Now we'll use this to create a new <b>Application</b> on iTunes Connect.
<h4>iTunes Application</h4>
Log onto <a href="https://itunesconnect.apple.com/" target="_blank">iTunes Connect</a>, click “Manage Your Applications”, and then “Add New App”. Enter in an App Name, SKU number, and the Bundle Identifier you just created. Notice you have to fill every single fields, you can just put placeholders for now and change the informations later.

<h4>In App Purchases</h4>
Now that our Application is created, we can enter the "Manage In App Purchase" section of iTunes Connect, for this Application.

<a href="http://fovea.cc/blog/wp-content/uploads/2013/06/Screen-Shot-2013-06-07-at-9.47.41-AM.png"><img class="aligncenter size-medium wp-image-48" alt="Manage In App Purchases" src="http://fovea.cc/blog/wp-content/uploads/2013/06/Screen-Shot-2013-06-07-at-9.47.41-AM-300x111.png" width="300" height="111" /></a>

Inside the In-App Purchase Manager, click "Create New", then select the appropriate type of In-App Purchase. "Consumable" and "Non-Consumable" are the most common option. For virtual currencies, you'll select "Consumable". To unlock a feature, you'll pick "Non-Consumable".

Follow the steps, it's pretty straightforward: Name, price, descriptions and so on. The important part for now is the Product ID, you'll need this in your code!

Last, you will need a "Sandbox" user account. Enter the "Manage users" section of iTunes connect to create one.