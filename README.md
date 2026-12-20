# JARVIS Android Cloud Build Starter

This is an early native Android prototype plus a GitHub Actions workflow to build a debug APK in the cloud.

## Use from an Android phone (no PC)
1. Open Chrome and visit https://github.com. Sign in.
2. Create a repository. For the simplest first setup, choose Public (you can change visibility later).
3. In the browser menu, enable **Desktop site** if the mobile layout hides repository controls.
4. Extract this ZIP on your phone using My Files. Upload the *contents* of the extracted folder to the repository root. Include the hidden `.github` folder and its `workflows/build-apk.yml` file. If the upload picker hides dot-folders, create `.github/workflows/build-apk.yml` using GitHub's **Add file > Create new file** page and paste the workflow from this project.
5. Open the repository's **Actions** tab. Select **Build JARVIS APK** and tap **Run workflow**. A push to `main` also starts a build automatically.
6. Open the completed run, scroll to **Artifacts**, and download **JARVIS-APK**. Extract the downloaded artifact ZIP; it contains `app-debug.apk`.
7. Tap `app-debug.apk` to install. If Android asks, allow Chrome or My Files to install unknown apps.

## Current prototype limitations
The starter has tap-to-talk, Android text-to-speech, and a few basic commands. It does not yet include a wake-word listener, OpenAI integration, broad device search, or full phone automation. Speech voice depends on Android's installed TTS voices; select a male English voice in Samsung/Google text-to-speech settings if available.

The APK is a debug build, not a Play Store release. Do not install builds from repositories you do not trust. The app requests microphone access only when you start voice input. It does not upload conversations to an AI service.
