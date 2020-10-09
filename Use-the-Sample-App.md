To become familiar with the ButterflyMX Android SDK, review our demo app with basic functionality implemented.

## To get started with the sample app
1. Create a [Firebase project](https://firebase.google.com/docs/android/setup#console).
2. Get `ClientID` and `SecretID` from the ButteflyMX development team.

## Use the Sample App
1. Download the sample app from the [current repository](https://github.com/runslikebutter/android-demo-app/).
2. Add the file `./app/google-services.json` you got when setup the Firebase project for Android.
3. Update `ClientID` and `SecretID` inside the file 
```
./app/src/main/java/com/butterflymx/butterflymxapiclient/utils/ButterflyMxConfigBuilder.kt
```