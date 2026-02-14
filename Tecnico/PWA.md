# Configuración de PWA

## Descripción General
El proyecto está configurado como una Aplicación Web Progresiva (PWA), lo que permite que sea instalable en dispositivos móviles y de escritorio, y que funcione offline (si se configura el Service Worker, pendiente).

## Archivos Clave
- `public/manifest.json`: Contiene la metada de la aplicación (nombre, iconos, colores).
- `public/icons/`: Directorio que contiene los iconos generados para diferentes resoluciones.
- `index.html`: Enlaza el manifiesto y define el `theme-color`.

## Generación de Assets
Los iconos se encuentran en `public/icons`. Se requieren las siguientes variantes:
- `icon-192x192.png`: Icono estándar pequeño.
- `icon-512x512.png`: Icono estándar grande.
- `apple-touch-icon.png`: Icono para dispositivos iOS (180x180).
- `maskable-icon-*.png`: Iconos con área segura para máscaras de Android.

Para regenerar estos iconos, se recomienda usar una herramienta de generación de assets PWA a partir del archivo base `public/icon.png`.

## Verificación
Para verificar que la PWA está configurada correctamente:
1. Abrir las herramientas de desarrollador en el navegador.
2. Ir a la pestaña "Application" -> "Manifest".
3. Verificar que no haya errores y que los iconos se carguen correctamente.
