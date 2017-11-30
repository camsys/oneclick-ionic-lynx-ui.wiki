# Cordova Pluggins
* `ionic cordova plugin add cordova-plugin-inappbrowser` adds the ability to launch a browser in the app for external links
* `ionic cordova plugin add cordova-plugin-geolocation` adds goelocation for android and IOS
* `ionic cordova plugin add cordova-plugin-globalization` adds cordova tools to get the language of the phone for a default language.
* `ionic cordova plugin add cordova-plugin-whitelist` adds the option to whitelist external resources like AWS to pull in images and translation files.

# NPM Additions
* `npm install @types/google-maps --save-dev --save-exact` Extends the typescript definitions to include google maps library resources.
* `npm install --save @ionic-native/geolocation` Adds additional resources to tie into the cordova plugin.
* `npm install ng2-translate --save` Adds Angular 2 translation. I.e. google translation.
* `npm install ionic-native --save` Adds natively accessing some cordova functions <-- this may not be necessary

# Additional Notes
* The background image for the landing page was not being found. There seems to be an issue with relative paths for images when cordova converts the site into an app. Most images are fine without a relative path but the background css requires a url or relative path. I setup an asset images direct in S3 for the background image. This also means that this image can be changed easily and seasonally without an update from the app by replacing assets/img/find-page-background.jpg with any new image.