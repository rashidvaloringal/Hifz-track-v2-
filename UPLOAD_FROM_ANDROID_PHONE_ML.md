# GitHub-ലേക്ക് Android ഫോണിൽ നിന്ന് അപ്‌ലോഡ് ചെയ്യാനുള്ള നിർദ്ദേശങ്ങൾ

ഈ ZIP-ൽ Al-Halaqah വെബ് ആപ്പിന്റെ Capacitor Android source-ഉം APK build ചെയ്യാനുള്ള GitHub Actions workflow-ഉം ഉൾപ്പെടുത്തിയിട്ടുണ്ട്. ഇത് APK തന്നെയല്ല; GitHub Actions ആണ് APK നിർമ്മിക്കുക.

## ചെയ്യേണ്ടത്

1. ZIP ഫോണിൽ extract ചെയ്യുക.
2. Chrome-ൽ `https://github.com/rashidvaloringal/Hifz-track-v2-` തുറന്ന് login ചെയ്യുക.
3. Repository-യിലെ `main` branch തുറക്കുക.
4. **Add file → Upload files** തിരഞ്ഞെടുക്കുക.
5. Extract ചെയ്ത ഫോൾഡറിലെ ഫയലുകളും ഫോൾഡറുകളും repository root-ലേക്ക് അപ്‌ലോഡ് ചെയ്യുക. പ്രധാനമായി `.github/workflows/build-android-apk.yml`, `package.json`, `capacitor.config.json`, `www` ഫോൾഡർ എന്നിവ ശരിയായ അതേ പാതകളിൽ വരണം.
6. **Commit changes** അമർത്തുക.
7. Repository-യിലെ **Actions** tab തുറക്കുക. `Build Al-Halaqah Android APK` workflow പ്രവർത്തനം തുടങ്ങും. ആദ്യമായി workflow-ന് അനുമതി ചോദിച്ചാൽ അനുവദിക്കുക.
8. Build വിജയിച്ചാൽ Actions-ൽ ആ run തുറന്ന് **Artifacts** ഭാഗത്തുനിന്ന് `Al-Halaqah-debug-APK` ZIP ഡൗൺലോഡ് ചെയ്യുക.
9. ആ ZIP extract ചെയ്ത് `app-debug.apk` ടാബ്ലറ്റിൽ install ചെയ്യുക. Android settings-ൽ ആവശ്യപ്പെട്ടാൽ ഈ ഫയൽ മാനേജർ/ബ്രൗസറിന് “Install unknown apps” അനുമതി നൽകണം.

## ശ്രദ്ധിക്കുക

- `www` ഫോൾഡറിലെ നിലവിലുള്ള വെബ് ഫയലുകൾ repository-യിലെ പഴയവയുമായി merge/replace ചെയ്യണം; `www/www` എന്ന ഇരട്ട ഫോൾഡർ ഉണ്ടാകരുത്.
- `.github` hidden ഫോൾഡറാണ്. ഫോണിലെ file picker അത് കാണിക്കാത്ത പക്ഷം GitHub വെബ്സൈറ്റിൽ **Add file → Create new file** വഴി `.github/workflows/build-android-apk.yml` എന്ന പാതയിൽ workflow ഫയൽ വേർതിരിച്ച് സൃഷ്ടിക്കുക; ഈ ZIP-ലുള്ള അതേ ഉള്ളടക്കം paste ചെയ്യുക.
- ഈ APK build വിജയിച്ചാലും, എല്ലാ Quran പേജ് ഫോണ്ടുകളും offline-ൽ ലഭിക്കാൻ ആദ്യമായി ഇന്റർനെറ്റിൽ തുറന്ന് 604/604 ഫോണ്ട് ഡൗൺലോഡ് പൂർത്തിയാകണം. Audio, PDF/export, Android 9/10-ലെ save പ്രവർത്തനങ്ങൾ യഥാർത്ഥ ടാബ്ലറ്റിൽ പരിശോധിക്കണം.
- ഇത് debug APK ആണ്; Play Store release-നുള്ള signed release APK അല്ല.
