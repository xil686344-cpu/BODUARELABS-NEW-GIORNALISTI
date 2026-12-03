[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Giornalisti

![Giornalisti: interviste dentro, bozze di articoli fuori](docs/screenshot-giornalisti-it.png)

![Demo Giornalisti: registra, detta, virgoletta, esporta — passo passo](docs/demo-giornalisti-it.gif)

Web app, il tuo **quaderno del reporter locale**: registra l'audio delle interviste, detta dal vivo, tocca le frasi migliori per farle diventare virgolettati, riassumi in attacco + corpo, costruisci la bozza completa, esporta TXT. Tutti i dati restano sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 🎙️ Servizi: intervistato, luogo, registrazione audio (MediaRecorder) + dettatura live (Web Speech)
- ❝ Tocca-e-cita: tocca una frase per farla diventare virgolettato
- 📰 Bozza in un tap: titolo, attacco, corpo, virgolettati — copia o esporta TXT
- 🔊 Lettura ad alta voce (TTS), parole chiave, ricerca full-text, export CSV
- 🌐 5 lingue interfaccia, zero dipendenze, installabile, 100% offline

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Giornalisti.git
cd BoduareLabs-NEW-Giornalisti
```

1. Apri `index.html` (oppure `python3 server.py`).
2. Nuovo servizio: nome, intervistato, luogo — registra e detta, salva.
3. Apri l'Editor: tocca i virgolettati, Riassumi, Bozza articolo, esporta TXT.

## Privacy

Tutto resta sul tuo dispositivo (localStorage + audio di sessione).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
