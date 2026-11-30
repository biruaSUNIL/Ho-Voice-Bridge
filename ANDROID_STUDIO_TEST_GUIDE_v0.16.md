# Android Studio test guide · Ho-Voice-Bridge v0.16.0

## Open and build
1. Extract `HoVoiceBridge_AndroidStudio_Project_v0.16_AmaHoBhasa.zip`.
2. In Android Studio, choose **Open** and select the extracted project folder containing `settings.gradle`.
3. Use JDK 21 if that is the configured Gradle JDK for this project, then sync Gradle.
4. Select your Motorola G37 Power and press **Run**. If you prefer an APK, use **Build > Build APK(s)**.

## Verify the Ho-first flow
1. On first launch, the **Ho ↔ Languages** view should be selected.
2. The app should automatically install the bundled 18-phrase pack. It should not say “No Ho voice phrases installed yet” and must not require a hidden developer-menu import.
3. Select **I am communicating as**. Switch between “Ho speaker” and “Other-language speaker”.
4. Select Hindi, Odia or English as your language. The phrase selector should show phrases in the selected language.
5. Choose HB001. Confirm the Ho phrase appears in Warang Chiti and Roman-Ho together, with the supporting-language meaning.
6. Tap **Play selected Ho recording**. Confirm the matched filename is `HB001_ho.wav`.
7. Test HB012 too; it is the supplied M4A recording (`HB012_ho.m4a`).
8. Use the section bar to open **Record Ho**, **Community test**, and **More tools**. Confirm each view opens without needing to scroll through the whole app.

## If the pack appears empty
- Uninstall the older test build before installing v0.16.0; the Android application ID changed to `in.amahobhasa.hovoicebridge` to correct the project branding.
- The bundled version is v1.2; it replaces an older cached v1.1 pack automatically.
- If the app still shows an error, capture the screen and Android Studio Logcat before changing the workbook or phrase data.

The source project and audio paths were checked here, but this package has **not** been Gradle-built or device-tested in this environment.
