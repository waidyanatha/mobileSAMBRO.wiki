# Mobile Sahana Alerting and Messaging Broker

## For Users
* [Mobile SAMBRO User Guidelines](http://eden.sahanafoundation.org/wiki/UserGuidelines/SAMBRO/Mobile)

## For Developers
* [Mobile SAMBRO Blueprint](http://eden.sahanafoundation.org/wiki/BluePrint/CAPMobileApp)

### Managing APK Release
In order to upload an APK to Google Play Store, it needs to be
1. signed
2. aligned

This folder contains the necessary files to sign and align the APK.

Using Cordova CLI
-----------------
Cordova can take care of signing the APK itself in the release build process.

1. Copy sahana-release.keystore and release-signing.properties to platforms/android
2. run "cordova build android --release"

This will provide a signed and aligned version (android-release.apk).

Manual signing and aligning
---------------------------
Use the tools "jarsigner" and "zipalign".

1.	Execute 
		
		jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore ~/release.keystore FILE.apk

2. Execute
		
		zipalign -v 4 mobileSAMBRO-v1.apk mobileSAMBRO-v1-align.apk

zipalign is often not in the path, find it in $ANDROID_HOME/build-tools/VERSIONNUMER/
