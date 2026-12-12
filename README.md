# Pa Shkallë — aplikacion Android

## Çfarë ka në këtë dosje

| Skedari | Përshkrim |
|---|---|
| `PaShkalle-1.0.apk` | Aplikacioni i gatshëm për instalim (i nënshkruar) |
| `Pa-Shkalle-release.jks` | Çelësi privat i nënshkrimit — **mos e humb** |
| `index.html` | Faqja origjinale e shkarkuar nga Google Sites |
| `ios/` | Versioni për iPhone (projekt Xcode + udhëzime për `.ipa`) |

> **iPhone?** APK-ja nuk konvertohet në `.ipa`. Projekti iOS me të njëjtin përmbajtje
> ndodhet në `ios/` — shih `ios/README-iOS.md` për të prodhuar `.ipa` pa Mac
> (GitHub Actions) ose me Xcode.

## Instalimi në telefon

1. Kopjo `PaShkalle-1.0.apk` në telefon (kabllo, Bluetooth ose Google Drive).
2. Hape skedarin. Android do të kërkojë lejen "Instalo aplikacione të panjohura" — pranoje për aplikacionin që po e hap (Shkarkimet / Files).
3. Hap "Pa Shkallë" nga ekrani kryesor.

Aplikacioni punon **plotësisht offline** (Tailwind CSS është brenda APK-së). Vetëm fontet Inter/Plus Jakarta shkarkohen nga interneti nëse ka lidhje; pa internet përdoren fontet e sistemit.

## Detajet teknike

- Package: `al.pashkalle.app`
- Version: 1.0 (versionCode 1)
- minSdk 21 (Android 5.0) · targetSdk 36 (Android 16)
- Përmbajtja: `WebView` që hap `file:///android_asset/index.html`
- Nënshkrimi: RSA 4096, v1+v2+v3, vlefshmëri ~68 vjet

## Çelësi i nënshkrimit (i rëndësishëm)

```
Skedari : Pa-Shkalle-release.jks
Alias   : pashkalle
Fjalëkalimi (store dhe key): PaShkalle#2026
```

Kushdo që e ka këtë skedar + fjalëkalimin mund të nënshkruajë versione të reja të aplikacionit.
**Ndryshoje fjalëkalimin** dhe ruaje një kopje të sigurt (p.sh. password manager). Google Play e lidh aplikacionin me këtë çelës përgjithmonë — nëse humbet, nuk mund të publikosh më përditësime nën të njëjtin emër.

Për të ndryshuar fjalëkalimin:
```
keytool -storepasswd -keystore Pa-Shkalle-release.jks
keytool -keypasswd -alias pashkalle -keystore Pa-Shkalle-release.jks
```

## Për Google Play

Play Store **nuk pranon APK** për aplikacione të reja — kërkon `.aab` (Android App Bundle). Përveç kësaj:

1. **AAB**: duhet ndërtuar me Gradle (`./gradlew bundleRelease`) ose `bundletool`; ky build manual prodhon vetëm APK.
2. **targetSdk**: 36 ✅ (kërkesa aktuale për aplikacione të reja).
3. **Çelësi**: regjistrohu në Play App Signing dhe ngarko `Pa-Shkalle-release.jks` ose lëre Google ta menaxhojë çelësin.
4. **Politika "WebView wrapper"**: Play refuzon aplikacione që janë thjesht një faqe web e mbyllur, pa funksionalitet shtesë. Për të kaluar, shto vlerë reale (p.sh. punë offline, njoftime, ruajtje lokale, GPS për hartën, sinkronizim).
5. **Të detyrueshme**: privacy policy URL, Data safety form, content rating, ikonë 512×512, screenshot-e, përshkrim.

## Rindërtimi i APK-së

Build-i u bë pa Gradle, me `aapt2`, `javac`, `d8`, `zipalign`, `apksigner`.
Veglat dhe script-i ndodhen në:
`C:\Users\User\AppData\Local\Temp\opencode\apkbuild\` (`build.ps1`)

Hap `build.ps1` në PowerShell për ta rindërtuar pas çdo ndryshimi në `project\`.
