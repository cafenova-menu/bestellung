# Café Nova – Bestell-App einrichten

Die App besteht aus **einer Datei** (`index.html`):

- **Tablet (Kellner):** `https://cafenova-menu.github.io/bestellung/`
- **Küchenbildschirm (Speisen):** `https://cafenova-menu.github.io/bestellung/#kueche`
- **Thekenbildschirm (Getränke):** `https://cafenova-menu.github.io/bestellung/#theke`

Solange in `index.html` `const FIREBASE_CONFIG = null;` steht, läuft die App im **Demo-Modus**
(alles nur im selben Browser). Für den echten Betrieb mit zwei Geräten braucht ihr Firebase.

---

## 1. Firebase-Projekt anlegen (ca. 15 Minuten, kostenlos)

1. Auf **console.firebase.google.com** mit einem Google-Konto anmelden.
2. **Projekt erstellen** → Name z. B. `cafe-nova` → Google Analytics kannst du ausschalten.

## 2. Datenbank (Firestore) einrichten

1. Links **Build → Firestore Database → Datenbank erstellen**.
2. Standort in Europa wählen (z. B. `eur3` oder `europe-west3 (Frankfurt)`).
3. **Produktionsmodus** wählen.
4. Oben auf den Reiter **Regeln** → den kompletten Inhalt aus `firestore.rules` einfügen → **Veröffentlichen**.

## 3. Anmeldung einrichten

1. Links **Build → Authentication → Jetzt starten**.
2. Unter **Anmeldemethode** → **E-Mail/Passwort** aktivieren → Speichern.
3. Reiter **Nutzer** → **Nutzer hinzufügen** – drei Konten anlegen:
   - `tablet@cafenova.de` + Passwort
   - `kueche@cafenova.de` + Passwort
   - `theke@cafenova.de` + Passwort

   Die Adressen müssen nicht echt sein. Wenn du andere nimmst, musst du sie auch in den Regeln (Schritt 2.4) ändern.
   Nimm **sichere, eigene Passwörter** – damit kommt man an die Bestellungen.
4. Reiter **Einstellungen → Autorisierte Domains** → `cafenova-menu.github.io` hinzufügen.

## 4. App mit Firebase verbinden

1. Zahnrad oben links → **Projekteinstellungen** → unten bei „Meine Apps“ das Web-Symbol **`</>`** anklicken.
2. Name z. B. `bestellung`, Firebase Hosting **nicht** anhaken → **App registrieren**.
3. Du bekommst einen Block `const firebaseConfig = { apiKey: "...", ... };`
4. In `index.html` die Zeile `const FIREBASE_CONFIG = null;` ersetzen durch:

   ```js
   const FIREBASE_CONFIG = {
     apiKey: "...",
     authDomain: "...",
     projectId: "...",
     storageBucket: "...",
     messagingSenderId: "...",
     appId: "..."
   };
   ```

   (Die Werte sind nicht geheim – geschützt wird alles über Login + Regeln.)

## 5. Auf GitHub veröffentlichen

1. In der Organisation **cafenova-menu** ein neues Repository **`bestellung`** anlegen (Public, leer).
2. `index.html` hochladen (Terminal wie bei der Speisekarte oder „uploading an existing file“).
3. **Settings → Pages** → Deploy from a branch → `main` / `(root)` → Save.
4. Nach 1–2 Minuten läuft die App unter `https://cafenova-menu.github.io/bestellung/`.

## 6. Geräte einrichten

**Tablet:** Adresse öffnen → mit `tablet@…` anmelden → im Browser **„Zum Home-Bildschirm“** hinzufügen,
dann startet die App wie eine normale App.

**Küche:** Adresse mit `#kueche` öffnen → mit `kueche@…` anmelden → **„Küche starten“** antippen
(nötig, damit der Ton funktioniert) → Bildschirm-Sperre / Auto-Sperre am Gerät ausschalten.

**Theke:** Adresse mit `#theke` öffnen → mit `theke@…` anmelden → **„Theke starten“** antippen → Auto-Sperre ausschalten.

---

## Anpassen in `index.html` (ganz oben unter „EINSTELLUNGEN“)

- **Tische:** werden nicht vorgegeben. Über **„+ Neue Bestellung“** die Tischnummer eintippen (auch Text wie `Terrasse 2` geht). Über „Tisch … ändern“ kann ein Tisch umgesetzt oder mit einem anderen zusammengelegt werden.
- **Speisekarte:** `const MENU = ...` – Einträge sind `[Nummer, Name, Preis]`.
  ⚠️ Die Preise stehen hier **und** in der Speisekarte (`cafenova-menu.github.io`). Bei Preisänderungen beide anpassen.
- **Schnell-Notizen:** `const NOTES = ...`
- **Ab wann ein Bon rot wird:** `const LATE_MIN = 15;`

## Gut zu wissen

- **WLAN kurz weg?** Firebase speichert Bestellungen auf dem Tablet zwischen und schickt sie, sobald die Verbindung wieder da ist.
- **Abrechnung:** Die Summen sind nur zur Info. Abkassiert wird weiter über eure Kasse (Kassenvorschriften/TSE).
- **Kosten:** Für ein Café reicht der kostenlose Firebase-Tarif („Spark“) normalerweise locker.
