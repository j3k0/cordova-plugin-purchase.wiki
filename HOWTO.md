# Add Android Billing Key

Your license key for in-app billing should be added manually to your project. This key is found in `Services and API` in the Google Play Developer Console.

Create a file called `platform/android/res/values/billing_key.xml`. Set its content as follows:
```xml
<?xml version='1.0' encoding='utf-8'?>
<resources>
    <string name="billing_key">MIIB...AQAB</string>
</resources>
```
Replace `MIIB...AQAB` with your own android license key.

# Create New Products

# Create your iOS Application

<h4>App ID</h4>
The first step is to create an <b>App ID</b>, if you didn't already did so. Log onto your <a href="http://developer.apple.com/iphone/manage/bundles/index.action" target="_blank">iOS developer account</a>, select the <em>Identifiers</em> options, and click the <em>Plus</em> (+) button. Here I chose <em>cc.fovea.inapptutorial</em> as my Bundle Identifier.

<a href="http://fovea.cc/blog/wp-content/uploads/2013/06/app-id1.jpg"><img class="aligncenter size-medium wp-image-45" alt="Create Application ID" src="http://fovea.cc/blog/wp-content/uploads/2013/06/app-id1-300x117.jpg" width="300" height="117" /></a>

Now we'll use this to create a new <b>Application</b> on iTunes Connect.
<h4>iTunes Application</h4>
Log onto <a href="https://itunesconnect.apple.com/" target="_blank">iTunes Connect</a>, click “Manage Your Applications”, and then “Add New App”. Enter in an App Name, SKU number, and the Bundle Identifier you just created. Notice you have to fill every single fields, you can just put placeholders for now and change the informations later.
