# Interval Timer – PWA

Intervalový časovač pro trénink (40 sekund práce / 30 sekund pauza) jako Progresivní Webová Aplikace (PWA).

## Funkce

- 🏋️ **40 sekund práce** / **30 sekund pauza** – opakovaně
- 🔊 **Zvuková upozornění** – odpočítávání posledních 3 sekund + signál při přechodu
- ⏱️ **Počítadlo kol** a celkového času
- 📱 **PWA** – funguje offline, vypadá jako nativní aplikace
- 🔒 **Zůstává zapnutá obrazovka** během tréninku
- 🌙 **Tmavý design** – šetrný k očím

## Soubory

| Soubor | Popis |
|--------|-------|
| `index.html` | Hlavní stránka s aplikací |
| `manifest.json` | PWA manifest (název, ikony, barvy) |
| `sw.js` | Service Worker – umožňuje offline režim |
| `icon-192.png` | Ikona 192×192 px |
| `icon-512.png` | Ikona 512×512 px |
| `favicon.ico` | Favikona prohlížeče |

## Technologie

- HTML5 + CSS3 + Vanilla JavaScript
- Web Audio API (zvuky generované v reálném čase)
- Service Worker (offline režim)
- Screen Wake Lock API (zůstává zapnutá obrazovka)
- Manifest V3 (PWA)

## Licence

MIT – volně použitelné a upravitelné.
