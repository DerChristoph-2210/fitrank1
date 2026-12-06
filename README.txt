FITRANK 3.0 – PWA
==================

INHALT
- index.html: App-Oberfläche
- styles.css: Design
- app.js: Rangsystem, Leistungstests, lokale Daten, Challenges, Statistiken, Kamera-Vorschau und manueller Zähler
- manifest.webmanifest: PWA-Konfiguration
- sw.js: Offline-Caching
- Icons

WICHTIG: iPhone-Installation
Eine PWA kann nicht zuverlässig direkt aus einer lokalen Datei installiert werden.
Die Dateien müssen einmalig auf einem HTTPS-Webhost liegen. Danach auf dem iPhone:
1. Link in Safari öffnen (nicht in einem In-App-Browser).
2. Teilen antippen.
3. „Zum Home-Bildschirm“ wählen.
4. „Als Web-App öffnen“ aktivieren, falls angezeigt.
5. Hinzufügen.

Du brauchst keinen Mac und keinen App-Store. Für einen kostenlosen HTTPS-Host kannst du z.B. GitHub Pages verwenden. Der Nutzer muss dafür ein GitHub-Konto anlegen und die Dateien hochladen; FITRANK selbst benötigt kein Konto.

DATENSCHUTZ
Alle App-Daten (Profil, Tests, Challenges) werden mit localStorage lokal im Browser gespeichert. Sie werden nicht an einen Server gesendet. Daten können als JSON exportiert und wieder importiert werden. Löschen von Safari-Websitedaten kann lokale App-Daten entfernen – regelmäßig Backup exportieren.

KAMERA
Kamerazugriff erfordert HTTPS und eine explizite Freigabe. Diese Version zeigt eine Live-Kameravorschau und bietet einen manuellen Wiederholungszähler. Sie enthält KEINE automatische KI-Erkennung von Körperpositionen oder Wiederholungen. Automatische Pose-Erkennung würde ein zusätzliches ML-Modell und eine gerätespezifische Validierung benötigen. Der Kamerazähler überträgt den manuell gezählten Wert in den Leistungstest.

RANGSYSTEM
10 Leistungslevel: Recruit, Private, Private First Class, Specialist, Corporal, Sergeant, Staff Sergeant, Lieutenant, Captain, Major, General.
Der Gesamtlevel ist der abgerundete Durchschnitt der vier Disziplin-Level.
Split Squats: Es zählt die schwächere Seite.
FITRANK-Richtwerte sind eigene Spielwerte und keine medizinisch validierten Normen.
XP: pro Gesamtlevel und Test 100 XP; Challenge-Belohnungen sind im Code definiert.

BACKUP
Statistik → Daten exportieren.
Profil → Backup importieren.
