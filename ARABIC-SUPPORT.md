# Arabic support changes

This fork is configured for Modern Standard Arabic by default:

- The assistant system prompt asks JARVIS to answer in clear Modern Standard Arabic.
- Voice input has an Arabic option (`ar`) and defaults to it for a fresh setup.
- Android speech output detects Arabic-script replies and selects an installed Arabic Android TTS voice when available; otherwise it asks the Android TTS engine for Arabic.
- The existing Gemini API configuration is unchanged.

## Important phone setup

Arabic speech output depends on an Arabic voice being installed in Android. On the phone, open **Settings → System → Languages & input → Text-to-speech output** (the exact path varies by phone), choose the preferred TTS engine, and install/download an Arabic voice if offered. In JARVIS, open **Settings → Voice → Voice** and choose an Arabic voice if one is listed. Set **Languages I speak → Arabic**.

If the phone has no Arabic TTS voice installed, JARVIS can still show Arabic text, but the phone may not read it aloud correctly.

## Build an installable Android APK

The build environment used to prepare this source archive did not have the Android SDK/NDK installed, so an APK could not be compiled here. The repository already includes `.github/workflows/build-apk.yml` for building a debug APK on GitHub Actions:

1. Create a GitHub fork/repository and upload this modified source.
2. Open **Actions → Build APK → Run workflow**.
3. Wait for the workflow to finish, then download the **jarvis-apk** artifact from the completed run.
4. Extract the artifact and install the APK on the Android phone. Android may ask you to allow installation from that source.

The existing Gemini API key is not included in this source archive; enter your own key in JARVIS after installing.
