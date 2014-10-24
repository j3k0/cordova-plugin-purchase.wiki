#### Add Android Billing Key

In your project project, create a file called `platform/android/res/values/billing_key.xml`. Set its content as follows:
```xml
<?xml version='1.0' encoding='utf-8'?>
<resources>
    <string name="billing_key">MIIB...AQAB</string>
</resources>
```
Replace `MIIB...AQAB` with your android public key (found in `Services and API` in the Google Play Developer Console).