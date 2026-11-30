# Ho-Voice-Bridge v0.16.0 — Ama Ho Bhasa

## Fixed
- Corrected the app launch sequence: the Ho phrase renderer no longer runs before its pack-storage constant is initialized.
- Removed the launch-time network fetch dependency for the preloaded phrase pack.
- Embedded the workbook-matched v1.2 Ho pack so the 18 phrases initialize on first launch and work offline.
- Rebuilt phrase records from `HoVoiceBridge_Ho_Phrase_Mapping_v1.1_AudioMatched.xlsx`.
- Matched every recording using the exact workbook `ho_audio_filename` value; all 18 audio files are included.
- Preserved the Warang Chiti and Roman-Ho cells exactly; both are displayed together.
- Added language-aware phrase choices: the dropdown shows the selected supporting-language wording, while the card shows Ho script, Roman-Ho, meaning, and the matched Ho recording.
- Added a compact section navigator to reduce full-page scrolling on phones.
- Corrected project platform branding to **Ama Ho Bhasa**.

## Verification performed
- Workbook contains 18 phrase rows (HB001–HB018).
- All 18 declared audio filenames were found in the supplied audio archive.
- ZIP and source-level consistency checks are included in the final package.
- Android build/device playback must still be verified in Android Studio on the user's phone.
