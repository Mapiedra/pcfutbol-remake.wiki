# Configuración de PWA

## Descripción General
El proyecto funciona como una **Aplicación Web Progresiva (PWA)** completa. Utiliza `vite-plugin-pwa` para gestionar la generación del Service Worker y el manifiesto de la aplicación, permitiendo:

- **Instalación**: La app se puede instalar en escritorio y móviles como una aplicación nativa.
- **Soporte Offline**: Gracias al Service Worker y la estrategia de caché, la aplicación carga instantáneamente y funciona sin conexión a internet.
- **Actualizaciones Automáticas**: La aplicación detecta nuevas versiones y actualiza el Service Worker automáticamente (`autoUpdate`).

## Configuración Técnica (`vite.config.js`)
La configuración de la PWA se centraliza en `vite.config.js` mediante el plugin `VitePWA`.

```javascript
VitePWA({
  registerType: 'autoUpdate',
  includeAssets: ['favicon.ico', 'icons/*.png'],
  manifest: {
    // ... metadatos del manifiesto (nombre, colores, iconos)
  }
})
```

## Archivos Generados
Al ejecutar `npm run build`, el plugin genera en `dist/`:
- `sw.js`: El Service Worker que maneja la caché y el modo offline.
- `manifest.webmanifest`: El archivo de manifiesto generado dinámicamente.
- `registerSW.js`: Script para registrar el Service Worker.

## Desarrollo
En modo desarrollo (`npm run dev`), el Service Worker no suele estar activo por defecto para facilitar el debugging. Para probar la funcionalidad PWA completa:

1. Ejecutar `npm run build`
2. Ejecutar `npm run preview`

## Assets
Los iconos fuente se encuentran en `public/icons/` y son referenciados en la configuración del plugin. El archivo `public/manifest.json` original ha sido **eliminado** (o renombrado a `.bak`) en favor de la generación dinámica.
