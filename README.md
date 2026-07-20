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

## Jak nasadit na GitHub Pages (zdarma)

1. **Vytvořte nový repozitář** na GitHubu (např. `interval-timer`)
2. **Nahrajte všechny soubory** z této složky do repozitáře
3. **Jděte do Settings → Pages**
4. Vyberte zdroj: **Deploy from a branch → main → / (root)**
5. Klikněte **Save**
6. Po chvíli bude aplikace dostupná na: `https://<vaše-username>.github.io/interval-timer/`

## Jak nainstalovat na telefon

### Android (Chrome)
1. Otevřete stránku v Chrome
2. Klepněte na ⋮ (menu) → **"Přidat na plochu"** nebo **"Instalovat aplikaci"**
3. Aplikace se objeví mezi ostatními aplikacemi

### iPhone (Safari)
1. Otevřete stránku v Safari
2. Klepněte na **Sdílet** (čtverec se šipkou)
3. Vyberte **"Přidat na plochu"**
4. Aplikace se objeví na domovské obrazovce

## Technologie

- HTML5 + CSS3 + Vanilla JavaScript
- Web Audio API (zvuky generované v reálném čase)
- Service Worker (offline režim)
- Screen Wake Lock API (zůstává zapnutá obrazovka)
- Manifest V3 (PWA)

## Licence

MIT – volně použitelné a upravitelné.
