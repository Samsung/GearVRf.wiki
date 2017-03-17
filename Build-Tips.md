**Build artifacts**

The framework build produces two .aars. Apps need both. The aars are:
```
./GearVRf/GVRf/Framework/framework/build/outputs/aar/framework-debug.aar
./GearVRf/GVRf/Framework/backend_oculus/build/outputs/aar/backend_oculus-debug.aar
```

**gradle.properties**

These can be specified either in the project or the global gradle.properties. Unless explicitly mentioned it is recommended to modify the global one.

_OVR_MOBILE_SDK_

Full path to the Oculus Mobile SDK installation directory.

_ANDROID_NDK_HOME_

Full path to the Android NDK installation directory.