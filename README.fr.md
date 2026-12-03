[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Giornalisti

![Giornalisti : interviews dedans, brouillons dehors](docs/screenshot-giornalisti-fr.png)

![Démo Giornalisti : enregistrez, dictez, citez, exportez — pas à pas](docs/demo-giornalisti-fr.gif)

Web app, votre **carnet du reporter local** : enregistrez l'audio des interviews, dictez en direct, touchez les meilleures phrases pour en faire des citations, résumez en attaque + corps, construisez le brouillon complet, exportez en TXT. Toutes les données restent sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 🎙️ Reportages : interviewé, lieu, enregistrement audio (MediaRecorder) + dictée en direct (Web Speech)
- ❝ Touchez-pour-citer : touchez une phrase pour en faire une citation
- 📰 Brouillon en un geste : titre, attaque, corps, citations — copiez ou exportez en TXT
- 🔊 Lecture à voix haute (TTS), mots-clés, recherche plein texte, export CSV
- 🌐 5 langues d'interface, zéro dépendance, installable, 100 % hors ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Giornalisti.git
cd BoduareLabs-NEW-Giornalisti
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. Nouveau reportage : nom, interviewé, lieu — enregistrez et dictez, sauvegardez.
3. Ouvrez l'Éditeur : touchez les citations, Résumer, Brouillon, exportez en TXT.

## Confidentialité

Tout reste sur votre appareil (localStorage + audio de session). La documentation interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
