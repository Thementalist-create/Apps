# INKPRINT — Native iOS Build (`.ipa`)

Acest proiect împachetează aplicația **INKPRINT** într-un fișier nativ **`INKPRINT.ipa`** pentru iPhone, cu suport **CoreBluetooth nativ** (`@capacitor-community/bluetooth-le`) compatibil direct cu imprimanta **Fun Print / Mini Cat (`AE30 / AE01 / AE03`)**.

## Cum obții `INKPRINT.ipa` (3 pași, gratuit):

1. **Creează un repository nou pe GitHub** (ex: `inkprint-ios`, poate fi Public sau Private) și urcă toate fișierele din acest folder (inclusiv folderul `.github`).
2. Intră în tab-ul **Actions** din repository → selectează **Build INKPRINT iOS (.ipa)** → apasă **Run workflow** (sau rulează automat la primul push).
3. După ~3–4 minute, deschide run-ul verde și descarcă arhiva **`INKPRINT-iOS-IPA`** din secțiunea **Artifacts** — în interior ai **`INKPRINT.ipa`**.

## Cum îl instalezi pe iPhone de pe Windows:

1. Descarcă **Sideloadly** de pe https://sideloadly.io/ (gratuit).
2. Conectează iPhone-ul prin USB, trage **`INKPRINT.ipa`** în Sideloadly, introdu Apple ID-ul tău și apasă **Start**.
3. Pe iPhone: **Settings → General → VPN & Device Management** → apasă **Trust** pe profilul tău.
4. Deschide **INKPRINT** de pe ecranul principal, acceptă permisiunea **Bluetooth** și conectează-ți imprimanta Fun Print!
