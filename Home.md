# ButterflyMX Android Demo App

To become familiar with the ButterflyMX Android SDK, review our demo app with basic functionality implemented.

- **Clone this repository**

- **Download latest released AAR files:**
    
    URL: https://github.com/runslikebutter/android-sdk-repository
    
    Latest versions are:
    
    - `sdk-core-1.1.16.aar`
    - `sdk-call-1.2.0.aar`
    
    Place these in the Demo app `lib` folder:
    
    Example location on my Mac:  
    
    `/Users/<user>/Documents/BmxDemoApp/android-demo-app/app/libs`
    
- **In your `strings.xml` file add these entries:**
    
    ```xml
    
    // Using your CLIENT_ID & SECRET
    
    <string name="redirect_uri"> com.butterflymx.oauth://oauth</string>
    <string name="butterflymx_client_id">[CLIENT_ID]</string>
    <string name="butterflymx_secret_id">[SECRET]</string>
    ```
    
    In `ButterflyMxConfigBuilder.kt` those values are referenced as following:
    
    ```kotlin
    clientId = context.getString(R.string.butterflymx_client_id)
    secretId = context.getString(R.string.butterflymx_secret_id)
    ```
    
- **In your gradle file in the `dependencies` block.**
    
    Add the following.    
    
    ```kotlin
    implementation files('libs/sdk-call-release.aar')
    implementation files('libs/sdk-core-release.aar')
    ```
    

Now you can build the Demo app.