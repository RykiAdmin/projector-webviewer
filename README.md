# Projector Web Viewer

Fullscreen WebView for Android TV 14. Loads https://ww8.123moviesfree.net/home/
(change START_URL at the top of MainActivity.java to point elsewhere).

Remote: D-pad = move between links, OK = select, Back = previous page
(exits app when no history), Menu = reload.

## Build the APK (no installs): GitHub
1. Create a free repo at github.com and upload everything in this folder
   (keep the .github folder).
2. Open the Actions tab > "Build APK" > wait ~3 min.
3. Open the finished run > Artifacts > download ProjectorWebViewer-apk.zip.
   The .apk inside is what you put on Google Drive.

## Build with Android Studio
Open this folder, let it sync (use Gradle 8.9 if asked),
Build > Build APK(s) (or Build > Generate Signed Bundle / APK for release).
