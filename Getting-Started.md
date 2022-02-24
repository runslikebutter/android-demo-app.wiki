With ButterflyMX SDK your Android apps can receive video calls from the ButterflyMX intercom system and open the door.
<br/><br/>
_Note: our SDK supports x86 and x86_64 processor architectures, so to optimize your app final size please use [Android App Bundles](https://developer.android.com/guide/app-bundle)._

_We use Kotlin language for all code examples, all SDK features are also available from Java code._

### Prerequisites
Before you install the SDK you need to get `ClientID`, `SecretID` and `Redirect URI` from the ButteflyMX development team.

### 1. Configure a new repository
 ButteflyMX Android SDKs are stored on [GitHub Packages](https://docs.github.com/en/packages/learn-github-packages/about-github-packages).
 
a) To access GitHub packages you need to use a personal access token with the scope `read:packages`.
Please follow the [guide](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) to generate it.

b) Add a new repository to your Gradle file. The repository URL is `https://maven.pkg.github.com/runslikebutter/android-sdk-repository/`:
```
...
allprojects {
    repositories {
        // ...
         maven{ 
            url "https://maven.pkg.github.com/runslikebutter/android-sdk-repository/"
            name 'ButterflyMX'
            credentials {
                username = "YOUR_GITHUB_USERNAME"
                password = "YOUR_GITHUB_ACCESS_TOKEN"
            }
        }
    }
}
```

### Progaurd:
Add the following lines to your proguard-rules.pro file.
```
# ButterflyMX
-keep class com.butterflymx.sdk.core.rest.** { *; }
-keep class com.butterflymx.sdk.call.rest.** { *; }
-keep class moe.banana.jsonapi2.** { *; }
-keep class org.pjsip.** { *; }
# ButterflyMX for Twilio
-keep class tvi.webrtc.** { *; }
-keep class com.twilio.video.** { *; }
-keepattributes InnerClasses
```

### 2. Add dependencies
In Android Studio, add the SDK dependency to your app-level `build.gradle` file:  
```
dependencies {
  ...
implementation ‘com.squareup.retrofit2:retrofit:2.9.0’
implementation ‘com.squareup.retrofit2:converter-moshi:2.3.0’
implementation ‘moe.banana:moshi-jsonapi:3.3.1’
implementation ‘com.google.dagger:dagger:2.28.3’
kapt ‘com.google.dagger:dagger-compiler:2.28.3’

implementation 'com.butterflymx:sdk-core:1.1.12@aar'
implementation 'com.butterflymx:sdk-call:1.1.95@aar'
```
### 3. Modify Manifest.xml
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

* Service:  
```
<service android:name="com.butterflymx.sdk.call.AppService" android:stopWithTask="true" />
```
### 4. Configure SDK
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
  <td>SDK produces its own logs with the `ButterflyMX` tag. You can enable or disable it using this method. It enables by default.</td>
 </tr>
 <tr>
   <td>setLogger(Logger)</td>
   <td>Customize the logger to be used by SDK.</td>
 </tr>
</table>



### 5. Authorization
ButterflyMX system uses the OAuth2 authorization process, our SDK could help you with it or you can implement this process by yourself.

First of all you need to provide the `ClientID` and `Secret` to SDK, there are 2 ways to do it:
* Open your `/app/res/values/strings.xml` file and add the following:
```
<string name="butterflymx_client_id">[CLIENT_ID]</string>
<string name="butterflymx_secret_id">[SECRET]</string>
```
* Or provide them via [configurations](https://github.com/runslikebutter/android-demo-app/wiki/Getting-Started/#3-configure-sdk):
```
val config = BMXConfig.Builder()
                .setAuthConfig("CLIENT_ID", "SECRET")
                .build()
BMXCore.getInstance(context).setConfig(config)
```
**Use SDK for OAuth authorization**
1. Integrate an additional SDK

In your project, open your_app > Gradle Scripts > build.gradle (Module: app) and add the following:
* `dependencies` section `implementation 'net.openid:appauth:0.10.0'`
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
4. Ovveride `onActivityResult` method and pass the authorization result to `processAuthorizationResponse()` SDK method:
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

In a case, you have your own OAuth implementation you will get an access token and a refresh token as a result of the successful OAuth authorization, provide them to SDK:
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


SDK will automatically handle access token refresh, no matter you have used our's or your's OAuth implementation.



**Sign out** 

To finish the current user session call the `signOut()` method of Core SDK.
```
BMXCore.getInstance(context).signOut()
```

### 6. Request the permissions

SDK needs Camera and Microphone permissions for video calls, so [Request App Permissions](https://developer.android.com/training/permissions/requesting). We recommend requesting the permissions after a successful OAuth authorization.

_Note: Without these permissions SDK will continue to work, you could receive a call, see a call preview image, incoming video, but you cannot enable your camera or microphone, you cannot also hear a visitor. For the best practice and better user experience request these permissions and explain please its value for the user._


### 7. Register for new call statuses

SDK will notify your app about new call statuses, there are the following statuses:
<table style="width:100%">
  <tr>
    <th>Call Status</th>
    <th>Description</th> 
  </tr>
  <tr>
    <td>NEW</td>
    <td>Someone is calling you. Inform a user about a new call, we recommend to show a notification^. Optionally, you can provide a full-screen intent^^, it could be the same call activity as you use to show call preview, incomin video, ... .</td>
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

Several touch screens could call one user at the same time, so to identify each call please use its GUID.
To get the call GUID please use an object of the `Call` class provided with the new status. Use the method [process(CallDetailsLoadedListener)](https://github.com/runslikebutter/android-demo-app/wiki/Getting-Started#7-notify-sdk-about-new-call-statuses) of the same object with the callback parameter to get call details like panel name, preview image, etc.

```
BMXCall.getInstance(context).events.register(object : CallStateListener {
    override fun onCallState(state: CallState, call: Call) {
        Log.i("CallState", "New call status: $state, call GUID: ${call.guid})")
        when(state){
            CallState.NEW -> {
                // show an incoming call notification
            }
            CallState.ACCEPTED_ON_ANOTHER_DEVICE -> {
                // hide incoming call notification and show a new one to inform the user about the answered call on another device
            }
            CallState.ACCEPTED -> {}
            CallState.END -> {
                // Hide incoming call notification (or close incoming call screen). If user didnt react on the call - show missed call notification
            }
        }
    }
})
```
### 8. Notify SDK about new call statuses

The ButterflyMX server will notify your system about every new call status via [tenant level webhook](https://apidocs.butterflymx.com/core/v3/test/index.html#tenants-integrations) or [building level webhook](https://apidocs.butterflymx.com/core/v3/test/index.html#buildings-integrations). You need to deliver this information to your Android app ( e.g. using FCM or some another way) and notify the SDK about it.

For this purpose use `BMXCall.getInstance(context).getCall("CALL_GUID").process()` method. 

To get call details (panel name, preview image, etc.) add the optional callback parameter (an instance of `CallDetailsLoadedListener` class). This callback will provide an object of `CallDetails` class, the object contains all additional information about the call. We recommend using this information on notifications or incoming call screen.

```
BMXCall.getInstance(context).getCall("CALL_GUID").process(object : CallDetailsLoadedListener {
    override fun onCallDetailsLoaded(details: CallDetails) {
        Log.i(TAG, "The call with guid $guid was initiated from the touch screen ${details.panelName}")
    }
})
```

<table style="width:100%">
  <tr>
    <th>CallDetails fields</th>
    <th>Description</th> 
  </tr>
  <tr>
    <td>previewImageUrl</td>
    <td>Call preview image URL </td> 
  </tr>
  <tr>
    <td>notificationType</td>
    <td>Visitor type (could be visitor or delivery)</td> 
  </tr>
  <tr>
    <td>panelName</td>
    <td>Name of the touch screen which has called to you</td> 
  </tr>
  <tr>
    <td>panelId</td>
    <td>Touch screen ID which has called to you</td> 
  </tr>
</table>


### 9. Create an incoming call screen

ButterflyMX SDK allows your app to have 2-way video communication with our smart intercom. So you need to create UI to show incoming and outgoing video. We recommend creating an incoming call activity, show it after a user has reacted to an incoming call notification, or use it as [full-screen intent](https://developer.android.com/reference/android/app/Notification.Builder#setFullScreenIntent(android.app.PendingIntent,%20boolean)) for the incoming call notification.

1. Place 2 `SurfaceView` elements on your activity layout XML file `custom_call_activity_layot.xml`.
```
 <SurfaceView
        android:id="@+id/incoming_video_surface"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

 <SurfaceView
        android:id="@+id/outgoing_video_surface"
        android:layout_width="80dp"
        android:layout_height="100dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="8dp"
        android:visibility="invisible"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
```

2. Provide your `SurfaceView` objects to the SDK using the `preview` method of the instance of the `Call` class. For example, you can do it inside the `onCreate` method of the activity.
To get an instance of the `Call` class use `getCall("CALL_GUID")` method of the Call SDK. You will need this instance to do all actions with the call, so you can reuse it or get an instance before every interaction.

```
import com.butterflymx.sdk.call.interfaces.Call
...
class CustomIncomingCallActivity : AppCompatActivity() {
    private lateinit var mCall: Call
    private lateinit var mVideoViewIncoming: SurfaceView
    private lateinit var mVideoViewOutgoing: SurfaceView

    override fun onCreate(savedInstanceState: Bundle?) {
        // ...
        // get Call object
        mCall = BMXCall.getInstance(this@CallActivity).getCall(intent.getStringExtra("call_guid"))
        // Provide your SurfaceView objects to the SDK
        mVideoIncoming = findViewById(R.id.incoming_video_surface)
        mVideoOutgoing = findViewById(R.id.outgoing_video_surface)
        mCall.preview(mVideoViewIncoming, mVideoViewOutgoing)
    }
    
    override fun onDestroy() {
        // We recommend to hangUp the call in a case the user close the activity after the call has been accepted
        mCall.hangUp()
        // ...
    }
}
```
To implement other call experiences use an instance of `Call` class. We recommend to implement: open door, accept call, mute microphone, enable camera and hang up buttons.
<table style="width:100%">
  <tr>
    <th>Call class methonds</th>
    <th>Description</th> 
  </tr>
  <tr>
    <td>preview(SurfaceView, SurfaceView)</td>
    <td>Preview the call, it needs 2 SurfaceView for incoming and outgoing video.<br/><br/>


Before the answer() method will be used: incoming video SurfaceView will show an image of a visitor, another SurfaceView will show nothing (black screen, so you can hide it). No audio both way.
 
After the answer() method will be used: video from the smart intercom system will be displayed on the SurfaceView, android device camera will be disabled until you use enableCamera(Boolean) method.

Do not use this method if the call has been already finished.
 </td> 
  </tr>
  <tr>
    <td>answer()</td>
    <td>Answer the incoming call. Will start to stream video and audio from the smart intercom system to your android app and audio from the android device back to the ButterflyMX touch screen.</td> 
  </tr>
  <tr>
    <td>hangUp()</td>
    <td>Finish the call</td> 
  </tr>
  <tr>
    <td>openDoor()</td>
    <td>Open the door, you can open the door no matter the call was answered or not.</td> 
  </tr>
  <tr>
    <td>enableCamera(Boolean)</td>
    <td>Enable/Disable the current user device camera. It is disabled by default. It will take effect only after the call will be answered.
Throws a Security Exception if your app does not have the camera permission.</td> 
  </tr>
   <tr>
    <td>enableSpeaker(Boolean)</td>
    <td>Enable/Disable the speaker, it will take effect only after the call will be answered. It is enabled by default.</td> 
  </tr>
  <tr>
    <td>muteMic(Boolean)</td>
    <td>Mute or unmute the device microphone, it will take effect only after the call will be answered. It is unmuted by default.
Throws a Security Exception if your app does not have the microphone permission.
</td> 
  </tr>
  <tr>
    <td>guid</td>
    <td>Returns the current call GUID.</td> 
  </tr>
  <tr>
    <td>getState()</td>
    <td>Returns the current call state (NEW, ACCEPTED_ON_ANOTHER_DEVICE, ACCEPTED, END)</td> 
  </tr>
  <tr>
    <td>process()</td>
    <td>SDK will sync the current call status with the server. Use it on a new call status received from ButterflyMX webhooks.</td> 
  </tr>
  <tr>
    <td>process(CallDetailsLoadedListener?)</td>
    <td>SDK will sync the current call status with the server. Use it on a new call status received from ButterflyMX webhooks. Use it also to get asynchronously call parameters (panel name, panel id, visitor image URL, ...) for the current call, just add a listener as the parameter.</td> 
  </tr>
  <tr>
    <td>getDetails()</td>
    <td>Returns the object that contains the current call details (e.g. panel name, visitor image, visitor type ...). Returns Null if it has not loaded yet. To get it guaranteed add the callback param when you use process(CallDetailsLoadedListener) method.</td> 
  </tr>
</table>

3. Register call state listener inside the activity

You need to finish the activity when the call ends, so register a [call state listener](https://github.com/runslikebutter/android-demo-app/wiki/Getting-Started/#6-register-for-new-call-statuses) for your activity.
```
class CustomIncomingCallActivity : AppCompatActivity(), CallStateListener {
    private var callGUID: String? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        callGUID = intent.getStringExtra("call_guid")
        BMXCall.getInstance(this).events.register(this)
        // ...
    }

    // ...

   override fun onCallState(state: CallState, call: Call) {
        if(callGUID == call.guid) {
            // ignore all other calls
            return
        }
        when (state) {
            CallState.END, CallState.ACCEPTED_ON_ANOTHER_DEVICE -> {
                finish() // finish the activity
            }
            CallState.ACCEPTED -> {
                // Optionally update your UI (e.g. show camera and microphone buttons).
            }
        }
    }

    override fun onDestroy() {
        // ...
        BMXCall.getInstance(this).events.remove(this)
    }
}
```
