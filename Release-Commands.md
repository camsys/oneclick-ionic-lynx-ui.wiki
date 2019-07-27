# To Release to android
## QA Build
1. If updating any translations, make sure they are checked in at src/assets/i18n. The app needs to have its own copy of the translations, there is a problem with loading them dynamically from the web.
1. run the qa_android.sh commange in ../deploy
2. Once the build is complete find the apk in ../platforms/android/build/outputs/apk/ it will be named android-debug.apk
3. Pass APK (we have been using a shared folder in egnyte) to desired users.
4. Enjoy

## Production build
1. Open the config.xml file under root and increment the android-versionCode. This will look like <widget android-versionCode="101111"... This is necessary to upload a new artifact version into the app store.
2. Run the prod_android.sh command in ../deploy as ./deploy/prod_android.sh.
3. Once the build is complete find the apk in ../platforms/android/build/outputs/apk/release. It will be named andoird-release-unsigned.apk
4. If it isn't already there, copy the file lynx-release-key.jks to this directory - https://github.com/camsys/oneclick-devops/blob/master/lynx/lynx-release-key.jks
5. cd platforms/android/build/outputs/apk/release
6. Run `jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore lynx-release-key.jks android-release-unsigned.apk lynx-key-v1`
7. Enter the key's password and wait for signing to be complete. Password from here - https://github.com/camsys/oneclick-devops/blob/master/lynx/keytool_notes.txt
8. Run `zipalign -v 4 android-release-unsigned.apk <new name of apk for app>` You may need to add zipalign to your path or add it to the command. It is in `~/Library/Android/sdk/build-tools/26.0.0/`. For example, `~/Library/Android/sdk/build-tools/29.0.0/zipalign -v 4 android-release-unsigned.apk android-release-prod.apk`
9. Find the signed apk in the directory. It should have the new name e.g. android-release-prod.apk.

## Production Deployment of Beta Release to App Store
1. Go to the Android App Store - https://play.google.com/apps/publish/?account=7037244144972643010#AppListPlace
2. Login using common credentials - https://github.com/camsys/oneclick-devops/blob/master/lynx/AppstoreDetails
3. From the All Applications view, select the Lynx Trip Finder application.
4. Click on Release Management in the navigation pane.
5. Go to App Releases. The Open track is used for Beta releases. Do Edit Release.
6. On the New release to Beta page, drag and drop the new signed apk from your computer e.g. android-release-prod.apk.
7. Enter release notes in the What's new in this release section. These can be copied from the LYNX github releases page.
8. Click Save, click Review, and click Start Rollout to Beta. The previous artifact version will be archived. Click Create Release.
9. Share the opt-in URL with any new beta testers - https://play.google.com/apps/testing/app.lynx.onelick.camsys.
