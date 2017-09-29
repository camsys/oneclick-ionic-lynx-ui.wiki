# IOS Emulator Setup
Download Xcode from the mac store. <br>

after that install the ios simulator node module run: <br>
`npm install -g ios-sim`<br>

May need to update to latest version of OSX, uninstall and reinstall latest version of XCode, and follow instructions on this thread: https://github.com/phonegap/ios-sim/issues/218

This required uninstalling and reinstalling ```cordova platform ios```, and removing the cordova-plugin-console plugin.

If installed successfully, ```ionic cordova run ios``` should succeed.

# Android Emulator Setup
[Install Android Studio](https://developer.android.com/studio/index.html) from google <br>

Then choose these settings under the configuration button on the start screen:<br>
Navigate to: Appearance & Behavior > System Stteings > Android SDK <br> 
The tabs of interest are SDK Platforms and SDK Tools
* Android SDK for target Android version(s) (IceCreamSandwich and later)
* Android Platform Tool (Should already be installed)
* Android SDK Build Version 19.1.0+ (Should already be installed)
* Android Support Repository (Should already be installed)

Create an empty project and use this to manage your android virtual machines. <br>
Tools > Android > ADV

You'll have to create a virtual device (AVD) in Android Studio before you can run an android emulator.

You may also need to manually install HAXM if you're on OSX 10.13: https://blog.celogeek.com/201708/672/android-studio-emulator-haxm-on-mac-os-high-serria-10-13/

In theory all of these steps can be taken via command line options with the Android SDK, in practice these steps seem to get harder and harder to complete without the UI.

Additional instruction for deploying the app on app stores: 
https://ionicframework.com/docs/intro/deploying/
older details but also good documentation:
http://ionicframework.com/docs/v1/guide/publishing.html
