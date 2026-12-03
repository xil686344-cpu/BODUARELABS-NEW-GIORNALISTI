[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ Giornalisti

![Giornalisti: Interviews rein, Artikelentwürfe raus](docs/screenshot-giornalisti-de.png)

![Giornalisti-Demo: aufnehmen, diktieren, zitieren, exportieren — Schritt für Schritt](docs/demo-giornalisti-de.gif)

Web-App, dein **lokales Reporter-Notizbuch**: nimm Interview-Audio auf, diktiere live, tippe die besten Sätze an, um Zitate daraus zu machen, fasse zu Teaser + Hauptteil zusammen, erstelle den kompletten Entwurf, exportiere als TXT. Alle Daten bleiben auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 🎙️ Beiträge: Interviewpartner, Ort, Audioaufnahme (MediaRecorder) + Live-Diktat (Web Speech)
- ❝ Antippen-und-zitieren: Satz antippen, um ein Zitat daraus zu machen
- 📰 Entwurf per Fingertipp: Titel, Teaser, Hauptteil, Zitate — kopieren oder als TXT exportieren
- 🔊 Vorlesen (TTS), Schlüsselwörter, Volltextsuche, CSV-Export
- 🌐 5 UI-Sprachen, keine Abhängigkeiten, installierbar, 100 % offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Giornalisti.git
cd BoduareLabs-NEW-Giornalisti
```

1. Öffne `index.html` (oder `python3 server.py`).
2. Neuer Beitrag: Name, Interviewpartner, Ort — aufnehmen und diktieren, speichern.
3. Öffne den Editor: Zitate antippen, Zusammenfassen, Entwurf, als TXT exportieren.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage + Session-Audio). Die interne Dokumentation ist auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — vollständiger Text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
