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

5: In the build.gradle file for the main app, add TremorVideo to the dependencies list:
```
dependencies {
	compile project(':TremorVideo')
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

