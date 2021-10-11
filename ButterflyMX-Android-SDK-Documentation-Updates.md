## Update to version 1.1.13/1.1.96
1) Add new dependencies to your `build.gradle` file:
```
implementation 'com.twilio:video-android:6.3.0'
```

2) Update classes for video stream from `SurfaceView` to `com.butterflymx.sdk.call.BMXVideoView`.




## Update to version 1.1.12/1.1.95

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