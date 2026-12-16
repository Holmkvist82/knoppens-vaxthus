# Knoppens Växthus 🌱

Växthus-tamagotchi i realtid med trädgårdsmästaren **Knoppen**.
Spelet är en fristående HTML5-app (www/index.html) som paketeras som Android-app med [Capacitor](https://capacitorjs.com).

## Spela direkt (utan bygge)

Öppna `www/index.html` i valfri webbläsare — till exempel på mobilen:
"Lägg till på startskärmen" i Chrome gör det till en app-ikon. Spelet sparar i localStorage och
växterna fortsätter växa i realtid även när appen är stängd.

## Bygga APK

### Krav
- Node.js 20+ (nodejs.org)
- Något av:
  - **GitHub-konto** (enklast — bygger i molnet), eller
  - **Android Studio** + JDK 21 på din egen dator

### Alternativ A: bygga via GitHub Actions (rekommenderas, ingen installation)

1. Skapa ett nytt repository på github.com och ladda upp hela denna mapp.
2. Gå till fliken **Actions** i repot och kör workflown **Bygg APK**
   (körs automatiskt vid varje push).
3. När bygger är klart laddar du ner artefakten `knoppens-vaxthus-apk`
   (innehåller `app-debug.apk`).
4. Överför APK:en till telefonen och installera (tillåt "installera från okända källor").

### Alternativ B: bygga lokalt med Android Studio

```bash
npm install          # installera Capacitor
npx cap add android  # skapa Android-projektet (engångs)
npx cap sync         # kopiera spelet till Android-projektet
```

Öppna mappen `android/` i Android Studio → **Build → Build APK(s)**,
eller i terminalen:

```bash
cd android
./gradlew assembleDebug
```

APK:en hamnar i `android/app/build/outputs/apk/debug/app-debug.apk`.

### Ändra spelet
Redigera `www/index.html` (hela spelet finns i den ena filen), kör sedan `npx cap sync` och bygga igen.

## App-identitet
- App-ID: `se.knoppen.vaxthus`
- Namn: Knoppens Växthus

Vill du publicera på Google Play behövs en signerad release-APK
(keytool + `./gradlew assembleRelease`) — säg till om du vill ha hjälp med det.
