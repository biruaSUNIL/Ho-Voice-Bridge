# Ho-Voice-Bridge · Round 2 prototype · v0.16.1

**Ho-first, phrase-based communication with verified Ho voice playback and supporting-language text/voice tools.**

Developer and project owner: **Sunil Kumar Birua**  
Project: **Ho-Voice-Bridge**  
Project platform / language initiative: **Ama Ho Bhasa**  
Copyright: **© 2026 Sunil Kumar Birua** (software; see `LICENSE` and `ASSET_AND_DATA_RIGHTS.md`)

## Prototype scope
This is a working prototype, not a complete translation product. It provides a phrase-based flow for everyday communication, supporting-language phrase selection and speech playback, Ho phrase display in Warang Chiti, and playback of 18 supplied Ho phrase recordings (HB001–HB018). The Ho text, Roman-Ho, and Warang Chiti entries are copied from the latest supplied workbook; the 18 audio files are matched by their workbook filenames. The pack is preinstalled and works offline at launch.

## First-screen interaction

The app opens on **Ho ↔ Languages**. Select whether you are communicating as a Ho speaker or as a speaker of another language, choose your language, and select a phrase using wording in that language. The phrase card presents the supplied Ho text in Warang Chiti and Roman-Ho together, the selected supporting-language meaning, and the matching Ho audio. The 18 phrases are preinstalled; no developer-menu import is required. v0.16.1 uses the embedded phrase pack as fallback if WebView storage is empty or stale.

The compact section bar switches between communication, Ho recording, community testing, and additional tools so the user does not have to scroll through every feature.

## Start the web prototype with Docker
Prerequisite: Docker Engine / Docker Desktop with Docker Compose.

```bash
docker compose up --build
```

Open **http://localhost:3000**. The container serves the actual prototype from `web/index.html` and its bundled Ho voice pack/audio, not a default Nginx page. Stop with `Ctrl+C`; optionally run detached with `docker compose up -d` and stop with `docker compose down`.

No `.env` file or API key is required. `.env.example` is included for submission clarity; current prototype does not read environment variables.

## Android build
1. Open the project root (the folder containing `settings.gradle`) in Android Studio.
2. Use JDK 21 if configured for your Android Studio/Gradle environment; sync Gradle.
3. Build > Build APK(s).
4. Debug APK output: `app/build/outputs/apk/debug/app-debug.apk`.

The Android project uses the bundled WebView assets and the same local phrase/audio pack. On launch, the 18 phrase records install automatically; no hidden developer import is required. Check microphone permission when recording. The project source ZIP does not include a compiled APK.

## Included data
- `ho-voice-pack/HoVoiceBridge_Ho_Phrase_Mapping_v1.1_AudioMatched.xlsx`: latest supplied completed workbook; every audio file is matched by its exact `ho_audio_filename` value.
- `ho-voice-pack/ho_voice_pack.json`: app-readable pack with exact Ho text, Roman-Ho, Warang Chiti field, supporting translations and audio paths.
- `ho-voice-pack/audio/`: 18 recordings from `ho_voices.zip`.
- `web/`: static web deployment copy.
- `Pitch_Deck_HoVoiceBridge_Round2.pdf`: required text-readable pitch deck.
- `SUBMISSION_CHECKLIST.md`: final submission items and link placeholders.

## Important data QA note
The supplied workbook's two fields described as matching Warang Chiti text differ for **HB002, HB007 and HB013**. Both columns have been retained exactly as provided; the app displays the primary `ho_text_exact_warang_chiti` field. Please review these three rows before a future public language-pack release. No silent correction was made.

## Dependencies and limitations
- Android: Android SDK/Gradle, Android WebView, AndroidX WebKit.
- Web demo: Docker Compose and Nginx static serving.
- Supporting-language speech output: Android system Text-to-Speech or browser SpeechSynthesis, depending on runtime and installed voices.
- Microphone/recognition: browser/WebView capability and permission; support varies by device/browser/language. This is not guaranteed offline.
- Ho audio: local packaged recordings; no external AI or cloud API is required for the core phrase playback.
- No OpenAI, Google, or other secret API key is required to start or use the basic prototype.

## Verification status
Automated package checks verify the 18 phrase IDs, 18 matching audio files, workbook fields, JSON structure and archive integrity. **A real Docker container launch and Android APK build/device test were not run in this environment.** Run the Docker command above and test on a separate machine before submission if time permits.

## Credits
Designed and developed by Sunil Kumar Birua. Ho wording and own-voice recordings were supplied by the project developer/native Ho speaker. Community contributions are not included in this prototype pack. Supporting-language phrase data is included for prototype demonstration and should be checked by fluent speakers before field use.

## Optional live demo via GitHub Pages
The repository includes `.github/workflows/pages.yml` to publish the static `web/` demo. After pushing to the default `main` branch, enable GitHub Pages in repository Settings (GitHub Actions source) and wait for the workflow to complete. Use the deployment URL shown by GitHub as the optional live link. This is optional; the required Docker launch remains the evaluation path.


## v0.15 correction — Ho voice and script display
- The bundled v1.1 phrase pack is loaded on first startup and replaces an older cached v1.0 pack, preventing stale localStorage from hiding the supplied voice recordings.
- The Ho phrase screen now shows the supplied Warang Chiti text and Roman-Ho together.
- Noto Sans Warang Citi is bundled locally for both Android WebView and the static web build; the script display does not depend on the handset's installed font or internet access.
- The selected phrase displays its exact recording filename and loads a visible audio player. The play button uses that same player.
- All 18 phrase IDs have audio mappings from the supplied recording archive.

## Rebuild and verify
1. Open the folder containing `settings.gradle` in Android Studio.
2. Sync Gradle, select your Motorola G37 Power, and Run.
3. In the Ho voice section, select HB001, confirm both script lines, and play the shown `HB001_ho.wav` file. Repeat for HB012 (the supplied M4A) and at least one other phrase.
4. If you had installed an older build, clear app storage or uninstall the old app before installing this build, to avoid testing a stale app package.
5. For the web version, serve the `web/` directory over HTTP; do not open `index.html` as a `file://` page.
