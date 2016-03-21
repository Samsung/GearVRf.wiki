_These instructions work for Eclipse Mars only._

Usually the indexer doesn't find a ton of headers and symbols. After these few steps the indexer should work much better.

1. Window->Preferences->C/C++->Build->Environment

Define NDK_HOME and OVR_MOBILE_SDK that point to your NDK directory and your Oculus Mobile SDK directory respectively.

2. Framework's Project Properties->C/C++ General->Preprocessor Include Paths

In the "Entries" tab select "CDT User Setting Entries" and add these:
```
${NDK_HOME}/sources/cxx-stl/gnu-libstdc++/4.8/include/ (check "Contains system headers")
${NDK_HOME}/platforms/android-19/arch-arm/usr/include/ (check "Contains system headers")
${OVR_MOBILE_SDK}/VrAppFramework/Include/
${OVR_MOBILE_SDK}/VrAppSupport/VrModel/Src/
${OVR_MOBILE_SDK}/VrApi/Include/
${OVR_MOBILE_SDK}/LibOVRKernel/Src/
${OVR_MOBILE_SDK}/LibOVRKernel/Include/
```

Note: Make sure that the path dropdown option is set to "File System Path" when adding the entries above.

In the "Providers" tab check only these two:
"CDT User Setting Entries"
"CDT GCC Built-in Compiler Settings"


It is possible that Eclipse might require a restart before things start to work. It might even take manually removing all the index files (<workspace_directory>/.metadata/.plugins/org.eclipse.cdt.core/*.pdom).

--
Also goto Window->Preferences->C/C++->Build->Settings, choose the Discovery tab; select "CDT GCC Built-in Compiler Settings  [Shared]". Look below and add "-std=c++11" to the "Command to get compiler specs".