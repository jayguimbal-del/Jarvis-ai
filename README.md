# JARVIS Android Starter (v0.1)

A native Kotlin + Jetpack Compose starter for the Samsung Galaxy S23 Ultra.

## Included in this starter
- Dark cyan JARVIS-style interface
- Tap-to-talk using Android SpeechRecognizer
- Spoken responses using Android TextToSpeech (system voice; choose/install a male voice in Android settings if available)
- Basic commands: launch installed app by its exact displayed name, open Settings, open Camera, web search, tell time

## Not yet implemented
- Always-on “Hey JARVIS” wake-word engine
- Online AI backend / secure API proxy
- Broad private app-data search (Android sandbox restrictions apply)
- Full local photo/document indexing
- Deep device controls that require special Samsung/Android permissions

## Build the APK
1. Install Android Studio (latest stable) on a Windows/Mac/Linux computer.
2. Extract this ZIP.
3. In Android Studio choose **Open** and select the `JARVIS-Android` folder.
4. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
5. Connect the Galaxy S23 Ultra with USB debugging enabled, or use wireless debugging.
6. Press **Run** to install the debug build.
7. To create an APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
8. Android Studio will show the generated APK location. Transfer it to the phone and install, allowing installation from that source when Android asks.

## Device permissions
Grant microphone access when first prompted. Media permissions will be requested only when media indexing is added.

## Wake-word design
The current app deliberately uses a user-initiated microphone session. Android 14+ restricts microphone foreground services started from the background, and Android's standard SpeechRecognizer is not designed for continuous listening. A production wake-word feature should use a dedicated on-device keyword spotter, a clearly disclosed foreground service started while the app is visible, a persistent notification, and an obvious pause/stop control.

## Security
Never embed a private OpenAI API key in the APK. The production AI connection should call a small authenticated backend that stores the key server-side. The starter has no API key and does not transmit conversation content to an AI provider.
