[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | **🇪🇸 Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Giornalisti

![Giornalisti: entrevistas dentro, borradores fuera](docs/screenshot-giornalisti-es.png)

![Demo Giornalisti: graba, dicta, cita, exporta — paso a paso](docs/demo-giornalisti-es.gif)

Web app, tu **cuaderno del reportero local**: graba el audio de las entrevistas, dicta en vivo, toca las mejores frases para convertirlas en citas, resume en entradilla + cuerpo, crea el borrador completo, exporta TXT. Todos los datos quedan en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 🎙️ Reportajes: entrevistado, lugar, grabación de audio (MediaRecorder) + dictado en vivo (Web Speech)
- ❝ Toca-y-cita: toca una frase para convertirla en cita
- 📰 Borrador en un toque: título, entradilla, cuerpo, citas — copia o exporta TXT
- 🔊 Lectura en voz alta (TTS), palabras clave, búsqueda de texto completo, exportar CSV
- 🌐 5 idiomas de interfaz, cero dependencias, instalable, 100% sin conexión

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Giornalisti.git
cd BoduareLabs-NEW-Giornalisti
```

1. Abre `index.html` (o `python3 server.py`).
2. Nuevo reportaje: nombre, entrevistado, lugar — graba y dicta, guarda.
3. Abre el Editor: toca las citas, Resumir, Borrador, exporta TXT.

## Privacidad

Todo queda en tu dispositivo (localStorage + audio de sesión). La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
