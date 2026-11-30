# Workbook QA note · v1.1

The app data was rebuilt from `HoVoiceBridge_Ho_Phrase_Mapping_v1.1_AudioMatched.xlsx`.

- HB001–HB018 are present in sequence.
- Ho text and Roman-Ho values are copied from their exact workbook columns.
- Audio is linked by the exact `ho_audio_filename` cell value; HB012 uses M4A, the other 17 use WAV.
- The workbook's primary Ho text and secondary `warang_chiti_optional` field differ in HB002, HB007 and HB013. Both source fields remain unmodified in the workbook. The app displays the primary Ho text field with Roman-Ho; do not silently normalize these rows.
- Noto Sans Warang Citi covers every non-ASCII code point in the two Warang Chiti columns. Basic punctuation falls back to the system font.
