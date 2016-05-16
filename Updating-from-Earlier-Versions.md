# Updating your SDK to v3.12.x from earlier version
## Upgrading to SDK v3.12.x from SDK v3.11.x and v3.10.x
The TremorVideo SDK is now provided as an aar file intended to be used with AndroidStudio. While all previous API functions are preserved, it is recommended to review [Android Library Integration] (https://github.com/TremorVideoMobile/TremorVideo-Android-SDK/wiki/Android-Library-Integration) which contains detailed integration instructions.

If you are developing with ADT and require a jar, you can only use the 3.11.x release.

## Upgrading from Previous SDK (v3.9.1 and below)
Replace the old TremorVideo.jar file with the new one following the instruction above. Most of previous API functions are preserved. However, SDK 3.10 includes API updates since Android SDK 3.9.1, the following code changes are required to update your integration.
- Remove the calling of ```TremorVideo.start( )```
- For every time you want to show an ad:
  - Fetch a video ad by calling ```TremorVideo.loadAd()```
  - Call ```TremorVideo.showAd(...)``` to show a video ad

From SDK v3.10, the application should call ```loadAd``` to make an ad request, then ```showAd``` to display and ad. After an ad is displayed, another ```loadAd``` needs to be called in order to show the next ad. There is an expiration time of each ad, we recommend you to call showAd shortly after ad is ready. You can use adReady callback to check if an ad is ready.