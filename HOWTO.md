#### Add Android Billing Key

Your license key for in-app billing should be added manually to your project. This key is found in `Services and API` in the Google Play Developer Console.

Create a file called `platform/android/res/values/billing_key.xml`. Set its content as follows:
```xml
<?xml version='1.0' encoding='utf-8'?>
<resources>
    <string name="billing_key">MIIB...AQAB</string>
</resources>
```
Replace `MIIB...AQAB` with your own android license key.

#### Create New Products