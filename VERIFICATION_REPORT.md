# Verification report — Ho-Voice-Bridge v0.16.1

## Passed in this build environment
- v0.16.1 hotfix: embedded phrase pack is authoritative when localStorage is missing, stale, or incomplete; WebView storage failure cannot block phrase display.
- Fixed the premature Ho-pack renderer call that ran before the pack storage constant was initialized.
- Replaced launch-time fetch with a bundled pack bootstrap; no hidden developer import is needed.
- Compact phone navigation and language-direction controls added; Ho remains the initial view.
- PDF cover and launch-plan branding corrected to Ama Ho Bhasa.
- Source workbook phrase IDs HB001–HB018 verified in order.
- Ho text, Roman-Ho and secondary Warang Chiti fields match the supplied workbook cell-for-cell for all 18 rows.
- Uploaded `ho_voices.zip` contains exactly one matching recording for each HB001–HB018; files are copied with their supplied names/extensions.
- All 18 audio files were inspected with `ffprobe`; each returned valid audio stream metadata.
- Audio URL mapping and physical files were checked for all 18 phrase IDs.
- Noto Sans Warang Citi font is bundled locally in Android assets and web distribution.
- Font cmap covers every non-ASCII code point used in the workbook's two Warang Chiti columns (no missing code points).
- All three executable inline JavaScript blocks passed `node --check`.
- Static HTTP smoke test returned 200 for `index.html`, the pack JSON, the Warang Chiti font, and all 18 audio files.
- `ffprobe` confirmed an audio stream in all 18 supplied files (17 WAV/PCM and HB012 M4A/AAC).
- Font cmap contains all non-ASCII code points from both workbook Warang Chiti columns.
- Local HTTP smoke test returned 200 for the web app, pack JSON, font, and all 18 audio files.
- The ZIP archive is integrity-tested after packaging.

## Not yet run
- Android Studio Gradle sync/build and installation on the Motorola G37 Power.
- Actual audio playback on the user's Android device.
- Docker image build and `docker compose up`.

These remaining steps require Android Studio/SDK and Docker on the developer's computer. This report does not claim those tests passed.


## Android package branding
- Application ID / namespace: `in.amahobhasa.hovoicebridge`.
- Version code/name: `12` / `0.16.0-ho-first`.
