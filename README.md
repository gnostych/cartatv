# CartaTV — Prototipo Instalable (PWA) para Celular y Smart TV

Este paquete contiene el prototipo listo para abrir e instalar como aplicación web progresiva (PWA) tanto en tu **celular** como en tu **Smart TV**.

## ¿Qué incluye?
- `index.html`: Aplicación completa (App Móvil de control + Modo Smart TV 16:9 + horarios + música ambiental + caché local).
- `manifest.json`: Configuración para instalarla en pantalla de inicio como app independiente.
- `sw.js`: Service Worker con caché local (evita cortes si falla el internet en el local).
- `icon-192.png` / `icon-512.png`: Íconos de la aplicación.

## Paso 1: Subir el prototipo a una URL HTTPS gratuita
Para que Android, iPhone y Smart TV permitan instalar la app y activar el modo offline (`sw.js`), súbela a un hosting HTTPS gratuito como:
- **Netlify Drop** (arrastrar y soltar esta carpeta)
- **GitHub Pages**
- **Vercel** o **Cloudflare Pages**

## Paso 2: Instalar en tu celular
- **Android (Chrome):** Abre la URL → menú `⋮` → **Instalar aplicación** o **Agregar a pantalla de inicio**.
- **iPhone (Safari):** Abre la URL → botón **Compartir** → **Agregar a inicio**.
- Una vez instalada, elige el modo **App Móvil**.

## Paso 3: Probar / instalar en tu Smart TV
- **Android TV / Google TV / Fire TV:** Abre la URL en el navegador de la TV (por ejemplo, TV Bro o Chrome/Silk) y selecciona **Modo Smart TV → Abrir TV Completa**.
- **TVs Samsung / LG:** Puedes abrirla desde el navegador integrado en pantalla completa.

## Paso 4: Siguiente paso para sincronización real en la nube
En este prototipo local, los cambios se guardan en cada dispositivo (`localStorage`). Para que un cambio desde tu celular se refleje en tiempo real en una o varias Smart TVs físicas:
1. Conectar una base de datos en tiempo real (ej. **Firebase Firestore** o **Supabase Realtime**).
2. Asociar el código de 6 dígitos de la TV al ID del restaurante.
3. (Opcional) Empaquetar como `.apk` nativo usando **Capacitor** o **Bubblewrap (TWA)** para subirlo a Google Play Store / Android TV.
