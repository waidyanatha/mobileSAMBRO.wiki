# Mobile Sahana Alerting and Messaging Broker

## For Users
* [Mobile SAMBRO User Guidelines](http://eden.sahanafoundation.org/wiki/UserGuidelines/SAMBRO/Mobile)

## For Developers
* [Mobile SAMBRO Blueprint](http://eden.sahanafoundation.org/wiki/BluePrint/CAPMobileApp)

### Managing APK Release
In order to upload an APK to Google Play Store, it needs to be

1. signed
2. aligned

The easiest way to get a release-ready APK is to set the version number in config.xml to the next even number, push the changes and wait for the file with the appropriate version number in the dropbox folder (should take no longer than 3-4 minutes). Alternatively, the project dropbox folder contains the necessary files to sign and align the APK.

#### Using Cordova CLI

Cordova can take care of signing the APK itself in the release build process.

1. Copy sahana-release.keystore and release-signing.properties to platforms/android
2. run "cordova build android --release"

This will provide a signed and aligned version (android-release.apk).

#### Manual signing and aligning

Use the tools "jarsigner" and "zipalign".

1.	Execute 
		
		jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore ~/release.keystore FILE.apk

2. Execute
		
		zipalign -v 4 FILE.apk newFILE.apk

zipalign is often not in the path, find it in $ANDROID_HOME/build-tools/VERSIONNUMER/