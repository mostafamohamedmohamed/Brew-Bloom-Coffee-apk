# Cairo Coffee

React and Vite coffee-ordering app, packaged for Android and iOS with Capacitor.

## Run the web app

**Prerequisites:** Node.js 20 or newer for the web app. Capacitor CLI commands require Node.js 24 or newer.

1. Install dependencies with `npm ci`.
2. Set `GEMINI_API_KEY` in `.env.local` if you want to use Gemini-powered features.
3. Start the development server with `npm run dev`.

## Build mobile apps

The project uses Capacitor with `android/` checked in. Build the web app and sync it to the native project with:

```sh
npm run build
npm run cap:sync
```

Android builds require JDK 21 and the Android SDK. Open the project with `npm run cap:android`, or build a debug APK from the project root:

```sh
cd android
./gradlew assembleDebug
```

The debug APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

iOS development requires macOS, Xcode, and CocoaPods. Add the iOS project with `npx cap add ios`, sync it with `npx cap sync ios`, then open it with `npm run cap:ios`. A signed device build or distributable IPA also requires Apple signing credentials.

## Hosted build artifacts

The `Build mobile apps` GitHub Actions workflow runs on pushes and can be started manually from the Actions tab. It uploads:

- `android-debug-apk`: installable debug APK for Android testing.
- `ios-xcode-source`: generated iOS Xcode project and Capacitor source, packaged as a ZIP.
- `ios-simulator-app`: unsigned iOS Simulator app bundle, packaged as a ZIP. This is not an installable iPhone/iPad IPA.

Download either artifact from the completed workflow run.

The hosted artifacts do not contain a Gemini API key, so Gemini-powered features are disabled. The current client-side integration embeds any configured key in the app bundle; do not use a privileged production secret.
