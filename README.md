# Flor y las 3 Gatitas — Edición 32 bits (PC + Android APK)

Juego estilo RPG **32 bits** (480×300, iluminación cálida, música Web Audio API, 82 elementos interactivos, comida/juguetes escondidos que se reinician en cada nivel, y las 4 cartas exactas de Enzo).

## 1. Jugar en PC

- Haz doble clic en **`Jugar.bat`** o en **`index.html`**.
- Controles: `WASD`/Flechas, `E`/`Espacio` (revisar), `1`/`F` (Comida `Prrr♥`), `2`/`T` (Juguete `Miau♪`), `H` (Pista), `C` (Cartas), `M` (Sonido), `⛶`/`F11` (Pantalla completa).

## 2. Descargar / Instalar como App Android (`.apk`)

> Nota: En esta PC no están instalados Java, Node.js ni Android SDK, por eso no se puede compilar el archivo binario `.apk` localmente aquí. Todo el proyecto ya quedó **100% preparado** para generar el `.apk` descargable en minutos con cualquiera de estas 3 opciones:

### Opción A — La más fácil y gratis (sin instalar nada en PC): **GitHub Actions**
1. Crea un repositorio nuevo en GitHub y sube **toda esta carpeta** (incluida la carpeta `.github/workflows/build-apk.yml`).
2. Ve a la pestaña **Actions** en tu repositorio.
3. GitHub compilará automáticamente el APK (`Compilar APK Android`).
4. Entra al resultado y descarga **`Flor-y-las-3-Gatitas-APK`** → descomprímelo → tendrás **`app-debug.apk`** listo para pasar e instalar en tu celular Android.

### Opción B — Rápida vía web: **PWABuilder**
1. Sube los archivos `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` a **Netlify Drop** o **GitHub Pages** (con HTTPS).
2. Abre [pwabuilder.com](https://www.pwabuilder.com), pega la URL y pulsa **Package for Stores → Android** para descargar el `.apk`.
3. Además, si entras a esa misma URL desde **Chrome en Android**, puedes tocar **“Instalar aplicación”** y funciona **sin internet** gracias a `sw.js`.

### Opción C — Compilar en tu PC con Capacitor + Android Studio
Cuando instales **Node.js 20+**, **Java 17** y **Android Studio**:
```bash
npm install
npm run android:init
npm run android:open
```
En Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Controles en celular Android
Los controles táctiles aparecen automáticamente en el celular:
- **Cruceta izquierda (`▲ ◀ ▶ ▼`)**: mover a Flor
- **`E · Ver`**: revisar muebles, abrir cajones y leer cartas
- **`🐟 Prrr`**: usar Comida
- **`🧶 Miau`**: usar Juguete
- **`💡 Pista`**: pedir pista

## Estructura del proyecto
- `index.html` — Juego completo 32 bits (PC + táctil Android)
- `manifest.json` + `sw.js` — Configuración PWA offline
- `icon-192.png` + `icon-512.png` — Iconos de la app
- `package.json` + `capacitor.config.json` — Configuración Capacitor para APK
- `.github/workflows/build-apk.yml` — Compilación automática del `.apk` en la nube
- `www/` — Copia lista para empaquetar
- `Jugar.bat` — Lanzador rápido en Windows PC
