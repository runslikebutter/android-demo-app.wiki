ButterflyMX SDK enables Android apps to receive video calls from ButterflyMX intercom system and open the door.
<br>
## Prerequisites
Before you install the SDK:
1. If you haven't already, [add Firebase to your Android project](https://firebase.google.com/docs/android/setup).
2. Provide Legacy Server Key to ButterflyMX development team (go to Firebase Project settings -> Cloud Messaging -> Project credentials).
3. Get `ClientID` and `SecretID` from the ButteflyMX development team.

## Set up the ButterflyMX SDK
1. In Android Studio, add the SDK dependency to your app-level build.gradle file:  
```
dependencies {
  ...
implementation ‘com.squareup.retrofit2:retrofit:2.4.0’
implementation ‘com.squareup.retrofit2:converter-moshi:2.3.0’
implementation ‘moe.banana:moshi-jsonapi:3.2.2’
implementation ‘com.google.dagger:dagger:2.16’
kapt ‘com.google.dagger:dagger-compiler:2.16’

implementation 'com.butterflymx:sdk-core:0.0.5@arr'
implementation 'com.butterflymx.sdk.call:sdk-call:0.0.3@arr'
```

2. Add the following to your app's manifest:
* Permissions:  
```
<uses-permission android:name="android.permission.INTERNET" /> 
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

* A service:  
```
<service android:name="com.butterflymx.sdk.call.AppService" android:stopWithTask="true" />
```

3. Modify the class that extends FirebaseMessagingService:
* Notify the SDK on a new FCM token. Add lines inside `onNewToken(token: String?)` function:
```
override fun onNewToken(token: String?) {
    if (ButterflyMxApp.getInstance(this).isAuthorized())
        ButterflyMxApp.getInstance(this).registerCloudMessaging(token)
    ...
}
```
* Notify the SDK on a new cloud message. Add lines inside `onMessageReceived(remoteMessage: RemoteMessage?)` function:
```
override fun onMessageReceived(remoteMessage: RemoteMessage?) {
    if (ButterflyMxApp.getInstance(this).notifyCloudMessageReceived(remoteMessage.from!!, remoteMessage.data)) {
        return // no needs to continue, this is a cloud message from ButterflyMX system
    }
   ...
}
```
`notifyCloudMessageReceived(...)` function returns true if it is a cloud message from the ButterflyMX system


## Working with the SDK

### Authorization
ButterflyMX system uses oAuth2 authorization process, you can implement this process by your self or SDK could help you with it.
<br>_No needs to call it every time an app starts._

#### Your own oAuth implementation
After you get an access and a refresh token, provide them to SDK:
```
BMXCore.getInstance(this).authorize(AuthToken("ACCESS_TOKEN", "REFRESH_TOKEN"), object : RequestCallBack {
            override fun onSuccess() {
                ...
            }

            override fun onFailure(e: Exception) {
                ...
            }
        })
```

#### Use SDK for oAuth authorization
1. Provide the client ID and secret to SDK, there are 2 ways to do it:
* Open your /app/res/values/strings.xml file and add the following:
```
<string name="butterflymx_client_id">[CLIENT_ID]</string>
<string name="butterflymx_secret_id">[SECRET]</string>
```
* Or provide them directly to SDK:
`BMXCore.getInstance(this).setAuthConfig("CLIENT_ID", "SECRET")`

2. Integrate additional SDK
In your project, open your_app > Gradle Scripts > build.gradle (Module: app) and add the following:
* `dependencies` section `implementation 'net.openid:appauth:0.7.1'`
* `defaultConfig` section
```
android.defaultConfig.manifestPlaceholders = [
     'appAuthRedirectScheme': 'com.butterflymx.oauth'
]
```
3. Register `AuthorizationListener` (Optional):
```
BMXCore.getInstance(this).events.register(object : AuthorizationListener {
    override fun onSuccess() {
        Log.d("AuthorizationListener", "authorization completed")
    }

    override fun onFailure(e: Exception) {
        Log.e("AuthorizationListener", "authorization fail with error: ${e.message}")
    }
})
```
4. Start an intent(provided by SDK) for oAuth authorization:
```
val oAuthIntent = BMXCore.getInstance(this).getAuthorizationRequestIntent()
startActivityForResult(oAuthIntent, REQUEST_CODE)
```
5. In your `onActivityResult` method, call `processAuthorizationResponse()` to pass the authorization results:
```
if (requestCode == REQUEST_CODE) {
    BMXCore.getInstance(this).processAuthorizationResponse(data!!)
} 
```

### Sign in(out)
* Sign in (deprecated).
<br>_No needs to call it every time an app starts._
```
val auth = AuthData.Builder()
        .setEmail("user.email@company.org")
        .setPassword("password")
        .setClientID("YOUR_CLIENT_ID")
        .setSecretID("YOUR_SECRET_ID")
        .setCallBack(object : RequestCallBack{
            override fun onSuccess() {
                // notify SDK about current FCM token
                val token = FirebaseInstanceId.getInstance()?.token
                ButterflyMxApp.getInstance(context).registerCloudMessaging(token ?: return)
                ... // notify a user about a successful result (e.g. go to another screen)
            }

            override fun onFailure(e: Exception) {
                ... // notify a user about a failure result (e.g. show alert dialog)
            }

        }).build()

ButterflyMxApp.getInstance(context).signIn(auth)
```
* Sign out
```
ButterflyMxApp.getInstance(context).signOut()
```

### Register for call events
Register your app for call events. You can do it before sign in.
<br>_(e.g. inside the class that extends android.app.Application, inside your main activity, ...)_
```
ButterflyMxCall.getInstance(context).events.register(object : CallReqStateListener{
    override fun onCallReqState(state: CallReqState, call: Call, panelID: String, panelName: String) {
        // inform the user about a new call status (e.g. show a notification)
        when(state){
            CallReqState.NEW -> {
                // A new call.
                // If you are going to accept a call later (e.g. after click on a notification),
                // you will need the call GUID, get it here Call.guid
            }
            CallReqState.ACCEPTED_ON_ANOTHER_DEVICE -> {
                // the call has been answered on another device
            }
            CallReqState.MISSED -> {
                // the call has been missed
            }
        }
    }
})
```

### Video call

_Note: SDK needs Camera and Microphone permissions for video calls, so [Request App Permissions](https://developer.android.com/training/permissions/requesting)._

To preview a call use the function 
```
Call.preview(incomingSV: SurfaceView, outgoingSV: SurfaceView, listener : CallStateListener)
```
An incoming video will be shown on `incomingSV`.  
To get a Call object use `manageCall(callGuid: String)` function.  
Example:
```
mCall = ButterflyMxCall.getInstance(this@CallActivity).manageCall(intent.getStringExtra("guid"))
mCall!!.preview(mVideoViewIncoming!!, mVideoViewOutgoing!!, object : CallStateListener {
    override fun onCallState(state: CallState) {
        runOnUiThread {
            when(state){
                CallState.DISMISSED -> finish()
            }
        }
    }
})
```

<br>To answer use `Call.answer()`. 
**You cannot open the door or enable camera/mic/speaker before answer the call.**
<br>To hang up use `Call.hangUp()`. 
<br>To open the door use `Call.openDoor()`. 
<br>To switch a microphone use `Call.muteMic(true/false)`. 
<br>To switch a speakerphone use `Call.enableSpeaker(true/false)`. 
<br>To enable a camera use `Call.enableCamera(true/false)`. 