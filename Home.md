Welcome to the oneclick-oinic-lynx-ui wiki!

Setting Up emulators (MAC system)  <br>
## IOS Emulator Setup
Download Xcode from the mac store. <br>

after that install the ios simulator node module run: <br>
`npm install -g ios-sim`<br>

## Android Emulator Setup
Either install android studio from google or run:<br>
`android sdk`<br>

Then choose these settings (These are stand alone components in android studio):<br>
* Android SDK for target Android version
* Android Platform Tool
* Android SDK Build Version 19.1.0+
* Android Support Repository

Then use the command line to configure you devices for a Nexus 5 (or another popular common size phone)<br>
`android avd`

Adding mobile p