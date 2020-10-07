With ButterflyMX SDK your Android apps can receive video calls from ButterflyMX intercom system and open the door.
<br/><br/>
_Note: our SDK supports x86 and x86_64 processor architectures, so to optimize your app final size please use [Android App Bundles](https://developer.android.com/guide/app-bundle)._

# Prerequisites
Before you install the SDK you need to get `ClientID`, `SecretID` and `Redirect URI` from the ButteflyMX development team.

# Getting Started
### 1. Add dependencies
In Android Studio, add the SDK dependency to your app-level build.gradle file:  
```
dependencies {
  ...
implementation ‘com.squareup.retrofit2:retrofit:2.4.0’
implementation ‘com.squareup.retrofit2:converter-moshi:2.3.0’
implementation ‘moe.banana:moshi-jsonapi:3.2.2’
implementation ‘com.google.dagger:dagger:2.16’
kapt ‘com.google.dagger:dagger-compiler:2.16’

implementation 'com.butterflymx:sdk-core:1.1.8@arr'
implementation 'com.butterflymx.sdk.call:sdk-call:1.1.93@arr'
```
### 2. Modify Manifest.xml
Add the following to your app's manifest:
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
### 3. Configure SDK
(Optional) You can change the default SDK configurations, set it before any SDK interactions (e.g. inside custom `Application` class `onCreate()` method) check an example below.
```
class CustomApp : Application() {

    override fun onCreate() {
        val config = BMXConfig.Builder()
                .setEndpointType(EndpointType.PROD)
                .setAuthConfig(clientId, secret)
                .enableDefaultLogger(false)
                .setLogger(CustomLogger())
                .build()
        BMXCore.getInstance(this).setConfig(config)
        // ...
    }
}

```
<table style="width:100%">
  <tr>
    <th>Builder Method</th>
    <th>Description</th> 
  </tr>
  <tr>
    <td>setAuthConfig(String, String)</td>
    <td>Set Client ID and Secret. By default value is read from Android Resources.</td>
  </tr>
 <tr>
   <td>setEndpointType(EndpointType)</td>
   <td>Set endpoint type, it could be: Production, Staging, Sandbox. By default it is Production.</td>
 </tr>
 <tr>
  <td>enableDefaultLogger(Boolean)</td>
  <td>SDK produces its own logs with the `ButterflyMX` tag. You can enable or disable it using this method. By default it enables.</td>
 </tr>
 <tr>
   <td>setLogger(Logger)</td>
   <td>Customize the logger to be used by SDK.</td>
 </tr>
</table>



### 4. Authorization
ButterflyMX system uses OAuth2 authorization process, you can implement this process by your self or SDK could help you with it.

First of all you need to provide the Client ID and Secret to SDK, there are 2 ways to do it:
* Open your /app/res/values/strings.xml file and add the following:
```
<string name="butterflymx_client_id">[CLIENT_ID]</string>
<string name="butterflymx_secret_id">[SECRET]</string>
```
* Or provide them via configurtions:
```
val config = BMXConfig.Builder()
                .setAuthConfig("CLIENT_ID", "SECRET")
                .build()
BMXCore.getInstance(context).setConfig(config)
```
**Use SDK for OAuth authorization**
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
BMXCore.getInstance(context).events.register(object : AuthorizationListener {
    override fun onSuccess() {
        Log.d("AuthorizationListener", "authorization completed")
    }

    override fun onFailure(e: Exception) {
        Log.e("AuthorizationListener", "authorization fail with error: ${e.message}")
    }
})
```
3. Start an intent(provided by SDK) for OAuth authorization:
```
private val REQUEST_CODE = 345;
// ...
val oAuthIntent = BMXCore.getInstance(context).getAuthorizationRequestIntent("YOUR_AUTH_REDIRECT_URI")
startActivityForResult(oAuthIntent, REQUEST_CODE)
```
4. Ovveride `onActivityResult` method and pass the authorization results to `processAuthorizationResponse()` SDK method:
```
private val REQUEST_CODE = 345;
// ...
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    if (requestCode == REQUEST_CODE && data != null) {
        BMXCore.getInstance(context).processAuthorizationResponse(data)
    } 
}
```

**Your own OAuth implementation**

In a case, you have your own OAuth implementation you will get an access token and a refresh token as a result of successful OAuth authorization, provide them to SDK:
```
BMXCore.getInstance(context).authorize(AuthToken("ACCESS_TOKEN", "REFRESH_TOKEN"), object : RequestCallBack {
            override fun onSuccess() {
                // You have successfully finished authorization
            }

            override fun onFailure(e: Exception) {
                // There are some problems with the authorization process, please check your tokens and the exception message.
            }
        })
```
**Token Expiration**


SDK will automatically handle access token refresh, no matter you have used our`s or your`s OAuth implementation.



**Sign out** 

To finish the current user session call the `signOut()` method of Core SDK.
```
BMXCore.getInstance(context).signOut()
```

### 5. Request the permissions

SDK needs Camera and Microphone permissions for video calls, so [Request App Permissions](https://developer.android.com/training/permissions/requesting). We recommend requesting the permissions after successful OAuth authorization.

_Note: Without these permissions SDK will continue to work, you could receive a call, see a call preview image, incoming video, but you cannot enable your camera or microphone, you cannot also hear a visitor from the panel side. For the best practice and better user experience request these permissions and explain please its value for the user._


### 6. Register for new call statuses

SDK will notify you about new call statuses, there are the following statuses:
<table style="width:100%">
  <tr>
    <th>Call Status</th>
    <th>Description</th> 
  </tr>
  <tr>
    <td>NEW</td>
    <td>One of the panels is calling you. Inform a user about a new call, we recommend to show a notification^. Optionally, you can provide a full-screen intent^^, it could be the same call activity as you use to show call preview, incomin video, ... .</td>
  </tr>
 <tr>
    <td>ACCEPTED_ON_ANOTHER_DEVICE</td>
    <td>The call has been already answered on another device using the same user account. Hide please the incoming call notification (or finish an activity) and notify the user that the call was answered on another device (e.g. create a new notification).</td>
 </tr>

 <tr>
    <td>ACCEPTED</td>
    <td>The call has been accepted by the current user. It is a good time to start the timer if you have it on your UI.</td>
 </tr>
 <tr>
    <td>END</td>
    <td>The call has been ended, hide incoming call notification or finish the incoming call activity. We recommend showing a missed call notification in case the user did not react on the call.</td>
 </tr>
</table>

_^  [notification](https://developer.android.com/training/notify-user/build-notification#urgent-message)_    
_^^  [full-screen intent](https://developer.android.com/reference/android/app/Notification.Builder#setFullScreenIntent(android.app.PendingIntent,%20boolean))_

Several panels could call one user at the same time, so to identify each call please use its GUID.
To get the call GUID please use an object of the `Call` class provided with the new status. The object also provides the call information like  

```
BMXCall.getInstance(context).events.register(object : CallStateListener {
    override fun onCallState(state: CallState, call: Call) {
        Log.i("CallState", "New call status: $state, call GUID: ${call.guid})")
        when(state){
            CallState.NEW -> {
                // show an incoming call notification
            }
            CallState.ACCEPTED_ON_ANOTHER_DEVICE -> {
                // hide incoming call notification and show a new one to inform the user about answered call on another device
            }
            CallState.ACCEPTED -> {
                // start the UI timer
            }
            CallState.END -> {
                // Hide incoming call notification (or close incoming call screen). If user didnt react on the call - show missed call notification
            }
        }
    }
})
```


3. Notify the SDK about new ButterflyMX call status

The ButterflyMX server will notify your system about every new call status via [tenant level webhook](https://apidocs.butterflymx.com/core/v3/test/index.html#tenants-integrations) or [building level webhook](https://apidocs.butterflymx.com/core/v3/test/index.html#buildings-integrations). You need to deliver this information to your Android app ( e.g. using FCM or some another way) and notify the SDK about it.

For this purpose use `BMXCall.getInstance(context).getCall(callGuid).process()` method. if you need additional call information like panel name, visitor image URL, ... -  use the optional callback parameter:
```
BMXCall.getInstance(context).getCall(guid).process(object : CallDetailsLoadedListener {
    override fun onCallDetailsLoaded(details: CallDetails) {
        // ...
    }
})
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
BMXCore.getInstance(context).setConfig(config)
```
_Note: Set it before any SDK interactions (e.g. inside `Application.onCreate()` method)._

### Authorization
ButterflyMX system uses OAuth2 authorization process, you can implement this process by your self or SDK could help you with it.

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

#### Your own OAuth implementation
After successful OAuth authorization you will get an access token and a refresh token, provide them to SDK:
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

#### Use SDK for OAuth authorization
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
3. Start an intent(provided by SDK) for OAuth authorization:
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

### Register for new call statuses
```
BMXCall.getInstance(this).events.register(object : CallStateListener {
    override fun onCallState(state: CallState, call: Call) {
        Log.i("CallState", "New call status: $state, call GUID: ${call.guid})")
        when(state){
            CallState.NEW -> {
                // you have a new incoming call
            }
            CallState.ACCEPTED_ON_ANOTHER_DEVICE -> {
                // the call has been answered on another device
            }
            CallState.ACCEPTED -> {
                // the call has been accepted
            }
            CallState.END -> {
                // Call has been ended, so you can close the call screen
            }
        }
    }
})
```

### Video call

_Note: SDK needs Camera and Microphone permissions for video calls, so [Request App Permissions](https://developer.android.com/training/permissions/requesting). We recommend requesting the permissions after successful OAuth authorization._

To preview a call use the function:
```
Call.preview(incomingSurfaceView: SurfaceView, outgoingSurfaceView: SurfaceView)
```
An incoming video will be shown on `incomingSV`.  
To get a Call object use `getCall(callGuid: String)` function.  
Example:
```
val mCall = BMXCall.getInstance(context).getCall(intent.getStringExtra("call_guid"))
mCall.preview(mVideoViewIncoming!!, mVideoViewOutgoing!!)
```

<br>To answer use `Call.answer()`. 
<br>To hang up use `Call.hangUp()`. 
<br>To open the door use `Call.openDoor()`. 
<br>To switch a microphone use `Call.muteMic(true/false)`. 
<br>To switch a speakerphone use `Call.enableSpeaker(true/false)`. 
<br>To enable a camera use `Call.enableCamera(true/false)`. 
<br>To get call details(panel name, preview image, ...) use the `Call.getDetails()` method. It could return null if it has not loaded yet. To guaranteed get it add the callback parameter when you use the `Call.process(callBack)` method.