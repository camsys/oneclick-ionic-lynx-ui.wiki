# To Release to android
## QA Build
1. If updating any translations, make sure they are checked in at src/assets/i18n. The app needs to have its own copy of the translations, there is a problem with loading them dynamically from the web.
1. run the qa_android.sh commange in ../deploy
2. Once the build is complete find the apk in ../platforms/android/build/outputs/apk/ it will be named android-debug.apk
3. Pass APK (we have been using a shared folder in egnyte) to desired users.
4. Enjoy

## Production build
1. Run the prod_android.sh command in ../deploy
2. Once the build is complete find the apk in ../platforms/android/build/outputs/apk/ is will be named andoird-release-unsigned.apk
3. Run `jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore lynx-release-key.jks android-release-unsigned.apk lynx-key-v1`
4. Enter the key's password and wait for signing to be complete.
5. Run `zipalign -v 4 android-release-unsigned.apk <new name of apk for app>` You may need to add zipalign to your path or add it to the command. It is in `~/Library/Android/sdk/build-tools/26.0.0/`

