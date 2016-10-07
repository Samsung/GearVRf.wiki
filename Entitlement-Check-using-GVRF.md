## Instructions

1. Download the [Oculus Platform SDK](https://developer3.oculus.com/downloads/platform/1.8.0/Oculus_Platform_SDK/). The current version has been tested with version 1.8.0.

2. Open `GearVRf/GVRf/Extensions/gradle.properties` and add the path to the SDK downloaded in step 1.

   `OVR_PLATFORM_SDK=/home/user/GearVRf/OVRPlatformSDK_v1.8.0/`

3. Go to `GearVRf/GVRf/Extensions/` and execute 

   `./gradlew -Pplatformsdk_support=true platformsdk_support:assembleDebug`

4. This should create the `platformsdk_support-debug.aar` in the `GearVRf-Demos/gearvrf-libs` folder.

5. Modify your sample's `build.gradle` file to include the aar above:
   ````
   dependencies {
       compile(name: 'platformsdk_support-debug', ext: 'aar')
   }
   ````
6. Next add the following lines to your application's `GVRMain.onInit()` method:
   ````
   PlatformEntitlementCheck.start(gvrContext, "application-id", new
           PlatformEntitlementCheck.ResultListener() {
               @Override
               public void onSuccess() {
                   Log.i(TAG, "onSuccess");
               }

               @Override
               public void onFailure() {
                   Log.i(TAG, "onFailure");
               }
           });
   ````

   Note: Do not try to run the app here, it would only result in an error:

   ````
   E/gvrf: ovr_PlatformInitializeAndroid failed with error -1
   W/System.err: java.lang.IllegalStateException: Could not initialize the platform sdk; error code: -1
   W/System.err:     at org.gearvrf.PlatformEntitlementCheck.start(PlatformEntitlementCheck.java:63)
   ````


7. Go to the [Oculus Dashboard](https://dashboard.oculus.com/) and create a new app. Update the API call above to use the provided app id.

8. Make sure your app matches the Oculus manifest requirements :

   https://developer3.oculus.com/documentation/publish/latest/concepts/publish-mobile-manifest/

9. Make sure the app is signed :

   https://developer3.oculus.com/documentation/publish/latest/concepts/publish-mobile-app-signing/

10. Compile and upload your build to the dashboard's **Store** channel, address any issues raised by the build validator.

11. Next, make sure your phone is connected to the Internet and the Developer mode is turned off. Insert the phone into the headset and launch Oculus home. Your app should now show up under library, go ahead and launch the app.

12. Finally, running your app (even in developer mode) should result in an onSuccess() when performing the entitlement check.