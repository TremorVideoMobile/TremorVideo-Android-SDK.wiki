**TremorVideo**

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

