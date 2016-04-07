### TremorVideo

TremorVideo exists as a static class containing the methods you use to interact with the SDK.

```Java
public static void initialize( Context context, String appID )
```
This method is used to initialize the TremorVideo static instance.  It is recommended that this method be called when your application launches. Only needs to be called once.

**Parameters**
<dl>
  <dt>context</dt>
  <dd>The context for your application.</dd>
  <dt>appID</dt>
  <dd>Your application’s unique appID.<em>tags</em></dd>
</dl>
```Java
public static void loadAd( ) throws Exception
```
‘loadAd’ is used to make a request to fetch a video ad. This method starts a background thread that communicates over the network to request ads and download them in background. You must call this method if you wish to show any ads. Callback “adReady” will be called when loadAd completes.

```Java
public static boolean showAd( Activity activity, int requestCode )
throws Exception
```
‘showAd’ attempts to show an ad on your behalf.
When showAd is called there will always be a corresponding callback to adComplete indicating whether an Ad was shown or not.

**Parameters**
<dl>
  <dt>activity</dt>
  <dd>The activity you are showing the ad from.</dd>
  <dt>requestCode</dt>
  <dd>A value that will be returned to you via your Activity’s ‘onActivityResult’. Please note that the request code must be non-negative as per the Android SDK documentation.<em>tags</em></dd>
</dl>
**Return Value**

true if the Tremor SDK displayed to screen. Otherwise false.  An unsuccessful attempt to display the ad may be the result of a no ad match, a download in progress, or an error.
```Java
public static void stop( )
```
‘stop’ is used to suspend the ad request and download process. This method works asynchronously to suspend the background thread. The results of calling stop may not take effect immediately. Use this method to stop the TremorVideo SDK from using any CPU and network resources. We recommend that this method be called when your application loses focus or when the application session has ended.
```Java
public static void destroy( )
```
‘destroy’ should be called when your Activity is destroyed, preferably in your Activity’s ‘onDestroy’ handler. This is used to shutdown any background processes and to perform some cleanup of the SDK. Failure to call this method may result in the SDK continuing to run in the background on the device.
```Java
public static boolean isAdReady()
```
‘isAdReady’ is used to check if a video ad is ready to be shown. (If you show a video ad in a frame, use ‘isManualAdReady’.

**Return Value**

true if a video ad is ready to be shown. Otherwise false.
```Java
public static void updateSettings( Settings settings )
```
‘updateSettings’ allows you to update targeting information and other custom settings you’d like to use.

**Parameters**
<dl>
  <dt>settings</dt>
  <dd>The settings to apply.</dd>
</dl>
```Java
public static String getSDKVersion( )
```
**Return Value**

String value of the current Tremor SDK version

```Java
public static AdViewManager showAdManual( Activity activity, ViewGroup container )
throws Exception
```
‘showAdManual’ attempts to show an ad inside of the container passed in.

**Parameters**
<dl>
  <dt>activity</dt>
  <dd>The activity you are showing the ad from.</dd>
  <dt>container</dt>
  <dd>If an ad is shown, it will be inserted into the container passed in. The ad will stretch to fill the bounds by specifying ‘FILL_PARENT’ for it’s width and height layout.<em>tags</em></dd>
</dl>
**Return Value**

An instance of the AdViewManager class is returned. This class is used to pass event information into the ad so that it may pause and resume itself when system events occur.

### AdViewManager
AdViewManager is only used when manually showing ads. It has various methods you must call to alert the ad of certain system level events.
```Java
public void onStop( )
```
This method should be called when the calling Activity’s onStop is called.
```Java
public void onResume( )
```
This method should be called when the calling Activity’s onResume is called.
```Java
public void onScreenOff( )
```
This method should be called when the device’s screen is turned off.
```Java
public void onScreenOn( )
```
This method should be called when the device’s screen is turned off and then back on.
```Java
public void onActivityResult( int requestCode, int resultCode, Intent data )
```
This method should be called when the current Activity’s onActivityResult is called.

### Callbacks to handle changes in Ad state
The Tremor SDK provides the following interface for you to track the state of an Ad after a request has been made to show one. The listener will need to implement the following methods of the interface:
