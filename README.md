# 🌟 AstroCalc PWA — Cálculos Astronómicos
**Estado Mayor Naval — V1.4 Lalo Edition**

---

## 📂 Archivos incluidos
```
astro-calc-pwa/
├── index.html        ← App principal
├── sw.js             ← Service Worker (modo offline)
├── manifest.json     ← Configuración PWA
├── icon-192.png      ← Ícono app (192×192)
├── icon-512.png      ← Ícono app (512×512)
└── README.md
```

---

## 🚀 Cómo publicar (NECESARIO para Android)

> ⚠️ Los Service Workers requieren HTTPS o localhost.
> No funcionan al abrir archivos directamente desde el explorador de archivos.

### Opción A — GitHub Pages (GRATIS, recomendado)
1. Crear cuenta en https://github.com
2. Crear nuevo repositorio público
3. Subir todos los archivos de esta carpeta
4. Ir a Settings → Pages → Source: `main` branch → Save
5. URL pública: `https://TU_USUARIO.github.io/NOMBRE_REPO/`
6. Abrir esa URL en la tablet Android con Chrome

### Opción B — Netlify Drop (más rápido)
1. Ir a https://app.netlify.com/drop
2. Arrastrar la carpeta `astro-calc-pwa/` al navegador
3. Netlify genera URL automáticamente (ej: `https://random-name.netlify.app`)

### Opción C — Servidor local en la tablet (avanzado)
1. Instalar **Termux** desde F-Droid
2. En Termux: `pkg install python && python -m http.server 8080`
3. Copiar los archivos a la carpeta home de Termux
4. Abrir Chrome en la tablet: `http://localhost:8080`

---

## 📱 Instalar en tablet Android
1. Abrir la URL en **Chrome para Android**
2. Esperar que cargue completamente (los recursos se cachean)
3. Chrome mostrará banner: **"Instalar AstroCalc"** → Tocar **Instalar**
4. Si no aparece el banner: menú (⋮) → **"Añadir a pantalla de inicio"**
5. La app aparecerá en el launcher como una app nativa ✅

---

## ✈️ Modo Offline
- Una vez instalada y abierta con conexión, **funciona completamente sin internet**
- El Service Worker cachea: HTML, CSS (Tailwind), iconos (Font Awesome), fuentes (Google Fonts)
- La barra roja superior indica cuando está sin conexión

---

## 🔧 Actualizar la app
Para actualizar a una nueva versión, cambiar `CACHE_NAME` en `sw.js`:
```js
const CACHE_NAME = 'astro-calc-v1.5'; // incrementar versión
```
