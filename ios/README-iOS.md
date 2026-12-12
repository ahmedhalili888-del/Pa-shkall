# Pa Shkallë — versioni për iPhone (.ipa)

APK-ja e Androidit **nuk kthehet** në `.ipa` — janë dy platforma të ndryshme.
Ky folder përmban të njëjtin aplikacion të ndërtuar për iOS (WKWebView me faqen
`index.html` + `tailwind.js` brenda aplikacionit, punon edhe offline).

Për të marrë skedarin `.ipa` duhet një makinë macOS me Xcode (ose ndërtim në
cloud). Më poshtë janë dy rrugët.

---

## Rruga A — GitHub Actions (pa Mac, falas)

1. Krijo një llogari falas në <https://github.com> dhe një repository të ri
   (privat ose publik), p.sh. `pa-shkalle`.
2. Në folderin `C:\Users\User\Desktop\APP APK` hap PowerShell dhe ekzekuto:

   ```powershell
   git init
   git add .
   git commit -m "Pa Shkalle - Android + iOS"
   git branch -M main
   git remote add origin https://github.com/<emri-yt>/pa-shkalle.git
   git push -u origin main
   ```

3. Në GitHub: **Actions → Build iOS IPA → Run workflow**.
4. Pas ~5–10 minutash, në fund të faqes së ndërtimit shkarko
   **Artifacts → PaShkalle-unsigned-ipa** (brenda është `PaShkalle-unsigned.ipa`).

Skema e ndërtimit: `.github/workflows/build-ios-ipa.yml`
(XcodeGen → xcodebuild archive → Payload/*.app → zip si .ipa).

## Rruga B — Mac me Xcode

```bash
brew install xcodegen
cd ios
xcodegen generate
open PaShkalle.xcodeproj
```

Në Xcode zgjidh ekipin tënd (Signing & Capabilities → Team), lidh iPhone-in dhe
shtyp **Run**. Për `.ipa`: **Product → Archive → Distribute App → Development**.

---

## Instalimi i `.ipa` në iPhone (pa App Store)

IPA-ja e prodhuar nga cloud-i është **e panënshkruar**; iPhone-i e pranon vetëm
pas nënshkrimit me Apple ID:

1. Në Windows instalo [Sideloadly](https://sideloadly.io) dhe iTunes (nga Apple).
2. Lidh iPhone-in me kabllo, hap Sideloadly, tërhiq `.ipa`-n brenda.
3. Shkruaj Apple ID-në tënde → **Start**. iPhone: **Settings → General → VPN &
   Device Management → Trust**.
4. Me Apple ID falas aplikacioni skadon pas **7 ditësh** (ripërtërihet duke e
   instaluar përsëri). Me Apple Developer (99 $/vit) zgjat 1 vit.

## Publikimi në App Store

Duhet llogari **Apple Developer Program** (99 $/vit) dhe ndërtim me certifikatë
shpërndarjeje (Distribution) + App Store Connect. Xcode e bën këtë në
**Product → Archive → Distribute App → App Store Connect**.

---

## Alternativa më e shpejtë (pa .ipa)

Faqja mund të përdoret si aplikacion në iPhone pa asnjë instalim:

1. Hap faqen në **Safari**.
2. Butoni **Share → Add to Home Screen**.
3. Ikona shfaqet në ekran dhe hapet si aplikacion normal.

## Skedarët

| Skedari | Roli |
|---|---|
| `ios/project.yml` | Përshkrimi i projektit Xcode (XcodeGen) |
| `ios/Sources/AppDelegate.swift` | Aplikacioni iOS: WKWebView që hap `index.html` |
| `ios/Resources/index.html` | Faqja e aplikacionit (e njëjta si në APK) |
| `ios/Resources/tailwind.js` | Tailwind lokal (punon offline) |
| `ios/Resources/Assets.xcassets/AppIcon.appiconset/icon-1024.png` | Ikona e aplikacionit |
| `.github/workflows/build-ios-ipa.yml` | Ndërtimi automatik i `.ipa` në cloud |
