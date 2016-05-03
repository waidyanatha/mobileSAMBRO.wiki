# Mobile Sahana Alerting and Messaging Broker

## For Users
* [Mobile SAMBRO User Guidelines](http://eden.sahanafoundation.org/wiki/UserGuidelines/SAMBRO/Mobile)

## For Developers
* [Mobile SAMBRO Blueprint](http://eden.sahanafoundation.org/wiki/BluePrint/CAPMobileApp)

### Managing APK Release
Finally, I managed to make the CI server (jenkins) automatically sign the release version of the app. That is, the files “android-release.apk” in the Dropbox are ready to be deployed to play store. Also, a named version “SAMBROmobile-version.apk” is provided, that is just a copy and kept for archiving purposes mainly, and intermediate installations.

So, for putting up a new version on Google Play Store, the easiest way is to set the version number in config.xml to the next even number and then wait for the file with the appropriate version number in the dropbox folder (should take no longer than 3-4 minutes). That’s it. Alternatively, a Readme is provided along with the key and build recipe in the dropbox folder as well.