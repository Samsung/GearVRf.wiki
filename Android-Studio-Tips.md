You can set OVR_MOBILE_SDK in Settings->Path Variables to point to wherever you have the Oculus Mobile SDK installed. The build will pick that up and use it instead of the default.

This NDK works fine: android-ndk-r11c-linux-x86_64.zip. The most recent one (a beta) leads to lots of C++ compilation errors. Application.mk needs to have its toolchain version bumped to 4.9.