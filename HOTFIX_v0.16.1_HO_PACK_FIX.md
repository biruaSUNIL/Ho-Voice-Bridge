# Ho-Voice-Bridge v0.16.1 — urgent Ho phrase/audio loading fix

## Root cause
The previous Android WebView build relied on the localStorage copy of the phrase pack when rendering the Ho phrase selector. If the installed app retained an empty or incomplete cached pack, the UI could report that no Ho phrases were installed even though the new build contained the 18-phrase pack. The bundled pack was not consistently treated as the authoritative fallback.

## Fix
- The embedded 18-phrase workbook-matched pack is now the source of truth when localStorage is empty, stale, unavailable, or incomplete.
- Cached packs are accepted only if all 18 phrase records contain Ho text, Roman-Ho, and a mapped audio URL/data URL.
- WebView storage exceptions no longer prevent the app from displaying the bundled phrases.
- The font loading check no longer blocks initialization.
- Android versionCode incremented to 13 / versionName 0.16.1-ho-pack-fix.

## Test after rebuild
1. Build the APK in Android Studio.
2. Uninstall the prior Ho-Voice-Bridge app (or clear its app storage) to remove the stale WebView cache.
3. Install the new APK.
4. Open the app and verify the phrase dropdown lists HB001–HB018.
5. Select HB001 and press Play selected Ho recording.
6. Select HB012 and test its M4A recording.
7. Verify Warang Chiti + Roman-Ho + meaning are visible.

This patch is source-checked. It has not been compiled or run on the user's phone in this environment.
