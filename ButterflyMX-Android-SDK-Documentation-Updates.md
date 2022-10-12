## Update to version SDK Call 1.1.96

We updated our SDK with the multiple video call providers support. A provider is chosen based on the software installed on an Intercom. SDK automatically identifies the source of the call and handles the processing.
In order to support multiple video call providers the SDK migration is required.

_Note: Starting from the SDK Call version 1.1.96 the video stream will be initiated immediately after `preview()` function has been used. We recommend do not previewing the video immediately without user interaction (before a user accepts a call or click on a notification). Because in this case a video stream and the call will be available only for the device that used `preview()` function first, other devices with the same user account will get the `END` call status._

1) Add new dependencies to your `build.gradle` file:
```
implementation 'com.twilio:video-android:6.3.0'
```

2) Update classes for video stream from `SurfaceView` to `com.butterflymx.sdk.call.BMXVideoView`:
```
    <com.butterflymx.sdk.call.BMXVideoView
        android:id="@+id/video_surface_incoming"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <com.butterflymx.sdk.call.BMXVideoView
        android:id="@+id/video_surface_outgoing"
        android:layout_width="80dp"
        android:layout_height="100dp"
        android:layout_marginStart="16dp"
        android:layout_marginTop="16dp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
```


## Update to version SDK Core 1.1.12 and SDK Call 1.1.95

- Support target SDK 30
- Support AndroidX


1) Migrate to AndroidX
2) Support for Java 8. Add the lines to your `build.gradle` file (`android` section)
```
compileOptions {
        sourceCompatibility 1.8
        targetCompatibility 1.8
    }
```
3) Update Auth library to `0.10.0`
```
implementation 'net.openid:appauth:0.10.0'
```
4) Update ButterflyMX SDK versions as follows:
```
implementation 'com.butterflymx:sdk-core:1.1.12@aar'
implementation 'com.butterflymx:sdk-call:1.1.95@aar'
```

## Update to version SDK Call 1.1.97 and Core 1.1.13
Following changes are required in order to perform migration

`Android minSdkVersion -> 24`

`Kotlin version -> ‘1.6.10’ this is due to the Dagger library`

`Dagger -> 2.41`

`Moshi -> implementation “com.squareup.moshi:moshi-kotlin:1.14.0”`

This no longer works
```
    implementation ‘com.butterflymx:sdk-core:1.1.12@aar’
    implementation ‘com.butterflymx:sdk-call:1.1.96@aar’
```

Needs to be replaced with this.
```
    implementation files(‘libs/sdk-call-1.1.97.aar’)
    implementation files(‘libs/sdk-core-1.1.13.aar’)
```