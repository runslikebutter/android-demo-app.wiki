ButterflyMX SDK enables Android apps to receive video calls from ButterflyMX intercom system and open the door.
<br>
## Prerequisites
Before you install the SDK you need to get `ClientID`, `SecretID` and `Redirect URI` from the ButteflyMX development team.

## Getting Started
1. In Android Studio, add the SDK dependency to your app-level build.gradle file:  
```
dependencies {
  ...
implementation ‘com.squareup.retrofit2:retrofit:2.4.0’
implementation ‘com.squareup.retrofit2:converter-moshi:2.3.0’
implementation ‘moe.banana:moshi-jsonapi:3.2.2’
implementation ‘com.google.dagger:dagger:2.16’
kapt ‘com.google.dagger:dagger-compiler:2.16’

implementation 'com.butterflymx:sdk-core:1.1.8@arr'
implementation 'com.butterflymx.sdk.call:sdk-call:1.1.92@arr'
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

3. Notify the SDK about every new ButterflyMX call status

The ButterflyMX server will notify your system about every new call status via Web Socket. You need to deliver this information to your Android app ( e.g. using FCM or some another way) and notify the SDK about it.

For this purpose use `BMXCall.getInstance(context).getCall(callGuid).process()` method. if you need additional call information like panel name, visitor image URL, ... -  use the optional callback parameter:
```
BMXCall.getInstance(this).getCall(guid!!).process(object : CallDetailsLoadedListener {
    override fun onCallDetailsLoaded(details: CallDetails) {
        // ...
    }
})
```


4. Notify the SDK on a new FCM token<BR/>
_(Optional. In a case, you use FCM to deliver call statuses directly from the ButterflyMX server instead of Web Sockets)_ <BR/>

Modify the class that extends FirebaseMessagingService, add lines inside `onNewToken(token: String?)` function:
```
override fun onNewToken(token: String?) {
    if (BMXCore.getInstance(this).isAuthorized())
        BMXCore.getInstance(this).registerCloudMessaging(token)
    ...
}
```

## Usage

### Configure SDK
You can change the default SDK configurations, check an example below:
```
val config = BMXConfig.Builder()
                .setEndpointType(EndpointType.PROD)
                .setAuthConfig(clientId, secret)
                .enableDefaultLogger(false)
                .setLogger(CustomLogger())
                .build()
BMXCore.getInstance(this).setConfig(config)
```
_Note: Set it before any SDK interactions (e.g. inside `Application.onCreate()` method)._

### Authorization
ButterflyMX system uses oAuth2 authorization process, you can implement this process by your self or SDK could help you with it.

First of all you need to provide the Client ID and Secret to SDK, there are 2 ways to do it:
* Open your /app/res/values/strings.xml file and add the following:
```
<string name="butterflymx_client_id">[CLIENT_ID]</string>
<string name="butterflymx_secret_id">[SECRET]</string>
```
* Or provide them directly to SDK:
```
val config = BMXConfig.Builder()
                .setAuthConfig("CLIENT_ID", "SECRET")
                .build()
BMXCore.getInstance(this).setConfig(config)
```

#### Your own oAuth implementation
After you get an access token and a refresh token, provide them to SDK:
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
1. Integrate additional SDK
In your project, open your_app > Gradle Scripts > build.gradle (Module: app) and add the following:
* `dependencies` section `implementation 'net.openid:appauth:0.7.1'`
* `defaultConfig` section
```
android.defaultConfig.manifestPlaceholders = [
     'appAuthRedirectScheme': 'YOUR_AUTH_REDIRECT_SCHEME'
]
```
_The Auth redirect scheme will be `com.butterflymx.oauth` for `com.butterflymx.oauth://oauth` redirect URI._

2. Register `AuthorizationListener` (Optional):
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
3. Start an intent(provided by SDK) for oAuth authorization:
```
val oAuthIntent = BMXCore.getInstance(this).getAuthorizationRequestIntent("YOUR_AUTH_REDIRECT_URI")
startActivityForResult(oAuthIntent, REQUEST_CODE)
```
4. In your `onActivityResult` method, call `processAuthorizationResponse()` to pass the authorization results:
```
if (requestCode == REQUEST_CODE) {
    BMXCore.getInstance(this).processAuthorizationResponse(data!!)
} 
```

### Sign out
```
BMXCore.getInstance(context).signOut()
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