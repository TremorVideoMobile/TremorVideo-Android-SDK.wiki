### Integration
The main steps to integrate the Android SDK are:

1. Importing the TremorVideo library into your project.
2. Importing Google Play Services
3. Add a TremorVideo Activity
4. Add runtime system permission request for Android 6.0 (API 23)
5. Calling the TremorVideo api from your app code

### Step 1: Importing the TremorVideo Library
1: Open the projects modules settings menu by right clicking on your app in the projects tab and selecting “Open Module Settings”

![](https://github.com/TremorVideoMobile/TremorVideo-Android-SDK/wiki/assets/Android_Project_Module.png)

2: Click the plus sign in the top left to add a new module.

![](https://github.com/TremorVideoMobile/TremorVideo-Android-SDK/wiki/assets/Android_Add_Module.png)

3: Select “Import .JAR/.AAR Package”

![](https://github.com/TremorVideoMobile/TremorVideo-Android-SDK/wiki/assets/Android_Import_AAR.png)

4: Fill in where you have extracted the AAR file and click finish.

![](https://github.com/TremorVideoMobile/TremorVideo-Android-SDK/wiki/assets/Android_extract_AAR.png)

5: In the build.gradle file for the main app, add TremorVideo and additional libraries to the dependencies list:
```
dependencies {
	compile project(':TremorVideo')
        compile 'com.android.volley:volley:1.0.0'
        compile 'com.google.code.gson:gson:2.8.0'
}
```
The TremorVideo library and its apis should now be available to your app.

### Step 2: Google Play Services Integration
For the TremorVideo library to function correctly Google-Play-Services must be included with your app. The TremorVideo sdk requires google play services 8.1 (rev27) or greater. You can include google play services into your app by adding the following to your build.gradle:
```
dependencies {
    compile 'com.google.android.gms:play-services:8.1.0'
}
```
For more information please check:
http://developer.android.com/google/play-services/setup.html for more

### Step 3: Add a TremorVideo Activity in app AndroidManifest.xml
To launch the Intent used to display a TremorVideo ad, you must first include an Activity for TremorVideo in your manifest. This is placed inside the ‘application’ node:
```XML
<activity 
	android:name="com.tremorvideo.sdk.android.videoad.Playvideo"
	android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
	android:hardwareAccelerated="false"
	android:exported="false">
	<intent-filter>
  	  <action android:name="com.tremorvideo.sdk.android.videoad.Playvideo" />
            <category android:name="android.intent.category.EMBED" />
	</intent-filter>
</activity>
```

### Step 4: System permission Integration
The TremorVideo SDK requires certain permissions to function correctly. In Android 6.0, the way permissions works have changed and there are now two steps that need to be carried out to get the required permissions.

1: Add permission in AndroidManifest.xml for Android API 22 and below
The following permissions need to be registered in the AndroidManifest.xml to request the listed permissions on app install.
This is for devices running Android 5.1 or lower, or if the targetSdkVersion of your app is 22 or lower.
```XML
<!-- Required Permissions -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>

<!-- Optional Permissions -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.VIBRATE"/>
<uses-permission android:name="android.permission.READ_PHONE_STATE"/>
<uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES"/>
```

2: Add code to request permissions at runtime for Android API 23
From Android 6.0, permissions are now requested at runtime. This applies if both the following are true:
- the device is running Android 6.0 (API level 23) or higher
- the apps targetSdkVersion is 23 or higher.

TremorVideo requires these permissions before an Ad is loaded:
* WRITE_EXTERNAL_STORAGE - required
* READ_PHONE_STATE - optional
* ACCESS_COARSE_LOCATION - optional
* ACCESS_FINE_LOCATION - optional

Because TremorVideo loads ads in the backgrounds the TremorVideo SDK will not request these permissions by itself. Instead the main app should request the permissions at a convenient time, prior to calling the TremorVideo.loadAd api.
If the permissions are not requested or the user denies the request then some ads will not load or some ad features will not be available.

The following is some example code to request permissions from the user:
```Java
public class Example extends Activity implements TremorAdStateListener {
    …
    private static final int PERMISSION_REQUEST_CODE = 0x1111;
    private static Activity _Activity = null;
    private static Context _Context = null;
    …

    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        _Activity = this;
        _Context = this.getApplicationContext();
        …
        //request runtime permission for API 23
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            requestPermissions();
        }
        …
    }


    // example code to request permissions required by TremorVideo
    // This code will present a dialogue to the user requesting the required permissions
    @TargetApi(Build.VERSION_CODES.M)
    public void requestPermissions(){
        String[] _Permissions = {
            Manifest.permission.ACCESS_COARSE_LOCATION,
            Manifest.permission.ACCESS_FINE_LOCATION,
            Manifest.permission.WRITE_EXTERNAL_STORAGE,
            Manifest.permission.READ_PHONE_STATE
        };
        for(String permission : _Permissions){
            if(_Context.checkCallingOrSelfPermission(permission) != PackageManager.PERMISSION_GRANTED){
                _Activity.requestPermissions(new String[]{permission}, PERMISSION_REQUEST_CODE);
            }
        }
    }
}
```

For more information on the new Android permissions model see:
http://developer.android.com/training/permissions/requesting.html

### Step 5: Code Integration
The following diagram shows the typical interaction and flow between an app and the TremorVideo SDK.

![](https://github.com/TremorVideoMobile/TremorVideo-Android-SDK/wiki/assets/Android_Code_Flow.png)

5.1: Initializing the SDK

Before any calls can be made to the TremorVideo SDK can be made it must first be initialized which can be done by the following code. You will need to pass it the main app activity and the ID provided to you by TremorVideo. This only needs to be called once and should be done as early as possible in your app. See the callback section for information on how to tell when the SDK has been successfully initialized.
```Java
TremorVideo.initialize( Example.this, “test”);
```

5.2: Loading an Ad

Once the SDK has been initialized you can call the following code to make an ad request and fetch a video ad. See the callback section for information on how to tell when an ad has been loaded.
```Java
try { 
    TremorVideo.loadAd();
} 
catch (Exception e) 
{
    Log.v("Example" + "load ad exception: " + e.getMessage());
}
```

5.3: Showing an Ad

Once an ad has been loaded it can be shown when you are ready with the following code, passing the main app Activity. See the callback section for information on how to tell when an Ad has finished displaying. (The requestCode parameter is used only if you do not want to implement a callback listener)
```Java
try { 
    if( !TremorVideo.showAd( Example.this, 1) )
        Log.v( "No Ad Ready." );
} 
catch (Exception e) 
{
    Log.v("Example" + e.getMessage());
}
```

5.4: Callbacks
The TremorSDK provides callbacks to notify the main app of certain events such as sdk initialization, when an ad is ready and when an ad is complete. To use this you must implement the TremorAdStateListener interface class.
The following code shows an example of how to show an Ad when it has been loaded and to check if it completed successfully or not.
```Java
public class Example extends Activity implements TremorAdStateListener 
{

    public void onCreate( Bundle savedInstanceState )
    {
	super.onCreate( savedInstanceState );	
	….	
	// Set the listener to listen for Tremor Ad State changes
	TremorVideo.setAdStateListener(this);
        ….
    }


    @Override
    public void adReady(boolean success) 
    {
	Log.d("Tremor Callback", "Tremor Ad Ready");
	if( success == true )
        {
	    try
            {
                // Call this code to show an ad
		TremorVideo.showAd(Example.this, TREMORVIDEO_REQUEST_CODE);
	    }
	    catch(Exception e)
	    {
		Log.v("Tremor Example", "Error showing ad.");
	    }
	}
    }

    @Override
    public void adComplete(boolean success, int responseCode)
    {
	if( success 
        {
	    Log.d("Tremor Callback", "Tremor Ad shown successfully");
	}
	else {
	    if( responseCode == 0 )
            {
		Log.d("Tremor Callback", "Tremor Ad failed to show: No Ads available");
	    } else {
		Log.d("Tremor Callback", "Tremor Ad failed to show: Error occurred");
	    }
	}
    }
}
```

5.4: Updating Custom Settings
The following code sets up a ‘Settings’ object and passes it to the SDK.  You can use this to pass in targeting information or other custom settings you’d like to use.
```Java
Settings settings = new Settings( );
settings.userAge = 27;
settings.userEducation = Setting.Education.CollegeBachelor;
settings.userZip = "10001";
settings.userGender = Settings.Gender.Male;

TremorVideo.updateSettings( settings );
```