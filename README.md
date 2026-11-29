# Legio Schlacht

Echtzeitschlachten und Provinzkampagne (Rom, Karthago und die Mächte Europas) als einzelne Webseite.
Die ganze Anwendung steckt in `index.html`. Es gibt keinen Server, keine Anmeldung und keine Abhängigkeiten außer der Schriftart von Google Fonts (ohne sie nimmt der Browser eine Ersatzschrift).

## Veröffentlichen mit GitHub Pages (ohne Programmieren)

1. Auf github.com einloggen und oben rechts **New repository** wählen. Name zum Beispiel `legio-schlacht`, Sichtbarkeit **Public** (GitHub Pages ist im kostenlosen Konto nur für öffentliche Repositories verfügbar).
2. Im neuen Repository **Add file → Upload files** wählen, `index.html` hineinziehen (der Name muss genau `index.html` lauten) und mit **Commit changes** bestätigen. Diese `README.md` kannst du ebenfalls hochladen.
3. **Settings → Pages**: Bei *Source* **Deploy from a branch** wählen, Branch `main`, Ordner `/ (root)`, dann **Save**.
4. Nach etwa ein bis zwei Minuten steht die Seite unter `https://DEIN-BENUTZERNAME.github.io/legio-schlacht/`.
5. Auf dem Handy: Seite öffnen und **Zum Home-Bildschirm hinzufügen** (iPhone: Teilen-Symbol → *Zum Home-Bildschirm*, Android: Browser-Menü → *App installieren* oder *Zum Startbildschirm*). Dann startet das Spiel wie eine App im Vollbild.

Eine neue Version einspielen: im Repository auf `index.html` klicken, oben rechts das Stift- oder Dreipunkte-Menü, **Delete** oder besser über **Add file → Upload files** die neue Datei mit demselben Namen hochladen und bestätigen. Nach einer Minute ist sie live. Falls der Browser noch die alte Version zeigt, die Seite neu laden.

Auf dem Handy lässt sich das Hochladen am einfachsten im Browser über die Desktop-Ansicht von github.com erledigen.

## Spielstände

Der Spielstand liegt im Speicher des Browsers, getrennt für jede Adresse und jedes Gerät. Ein Wechsel der Adresse (zum Beispiel von der Claude-Seite zu GitHub Pages) überträgt ihn nicht automatisch:

* Alte Adresse: **Spielstand → Als Code kopieren** und den Code in einer Notiz ablegen.
* Neue Adresse: **Spielstand → Code einfügen → Importieren**.

Wer Browserdaten löscht, verliert den lokalen Stand. Wichtige Stände deshalb gelegentlich als Code sichern.
