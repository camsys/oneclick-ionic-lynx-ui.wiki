# IOS Emulator Setup
Download Xcode from the mac store. <br>

after that install the ios simulator node module run: <br>
`npm install -g ios-sim`<br>

# Android Emulator Setup
[Install Android Studio](https://developer.android.com/studio/index.html) from google <br>

Then choose these settings under the configuration button on the start screen:<br>
Navigate to: Appearance & Behavior > System Stteings > Android SDK <br> 
The tabs of interest are SDK Platforms and SDK Tools
* Android SDK for target Android version(s) (IceCreamSandwich and later)
* Android Platform Tool (Should already be installed)
* Android SDK Build Version 19.1.0+ (Should already be installed)
* Android Support Repository (Should already be installed)

Then use the command line to configure you devices for a Nexus 5 (or another popular common size phone)<br>
`android avd`

Adding mobile p