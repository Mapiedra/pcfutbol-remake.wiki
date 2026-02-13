# Sistema de Audio y Configuración

Este documento detalla la arquitectura e implementación del sistema de audio, la gestión de configuraciones y los componentes de interfaz relacionados en PC Fútbol Remake.

## 1. Arquitectura General

El sistema se basa en un patrón de **Observer** centralizado en `AppState`.
- `AppState` mantiene el estado de la configuración (volumen, mute) y notifica cambios.
- `MusicPlayer` gestiona la música de fondo (archivos externos).
- `SoundEffects` gestiona los sonidos de la interfaz (generados dinámicamente).
- Ambos módulos se suscriben a los cambios en `AppState` y reaccionan ajustando su volumen o silenciándose.
- Los componentes de UI (`Settings`) leen el estado inicial y envían actualizaciones a `AppState`.

---

## 2. Gestión del Estado (`AppState`)

El estado de la configuración se gestiona en `src/core/AppState.js`.

### Estructura de Datos
```javascript
this.settings = {
  music: { volume: 80, muted: false, folder: 'PCFutbol 7' },
  effects: { volume: 100, muted: false }, // FX
  voices: { volume: 100, muted: false }   // Voces / Comentarios
}
```

- **folder**: Nombre de la subcarpeta dentro de `/assets/music/` que contiene la colección actual.

### Persistencia
- **Carga**: Al instanciarse `AppState`, se carga la configuración desde `localStorage` (`pcfutbol_settings`).
- **Guardado**: Cada vez que se actualiza una configuración con `updateSetting`, se guarda automáticamente en `localStorage`.

### Patrón Observer
Para desacoplar la UI de la lógica de audio, `AppState` implementa un sistema de suscripción:

```javascript
// Suscripción
appState.subscribe((event, data) => {
  if (event === 'settingChanged') {
    // Reaccionar al cambio
  }
})

// Notificación (en updateSetting)
this.notify('settingChanged', { category, setting: this.settings[category] })
```

---

## 3. Reproductor de Música (`MusicPlayer`)

Ubicación: `src/core/MusicPlayer.js`

El `MusicPlayer` es un singleton que gestiona la música de fondo.

### Inicialización e Intercambio
1. Lee la carpeta configurada en `AppState.settings.music.folder` (por defecto `PCFutbol 7`).
2. Carga `public/assets/music/[FOLDER]/playlist.json`.
3. Lee los archivos listados en dicho JSON.
4. Se suscribe a `AppState` para escuchar cambios de volumen, mute **y carpeta**.
5. Si se cambia la carpeta en las opciones, el reproductor reinicia la carga de la playlist y cambia la música automáticamente.
6. Inicia la reproducción aleatoria (si no está muteado).

### Lógica de Reproducción
- **Aleatoria**: Selecciona una canción al azar de la lista, evitando repetir la misma canción consecutivamente (si hay más de 1).
- **Auto-siguiente**: Escucha el evento `ended` del objeto `Audio` para lanzar la siguiente canción automáticamente.

### Comportamiento de Mute/Volumen
- **Cambio de Volumen**: Ajusta `audio.volume` en tiempo real.
- **Mute / Unmute**:
  - **Mute ON**: Pausa el audio y reinicia el tiempo (`currentTime = 0`). Se considera un "Stop".
  - **Mute OFF**: Inicia la reproducción desde el principio de la canción (o una nueva aleatoria).

### Gestión de Políticas de Autoplay
La mayoría de navegadores modernos bloquean la reproducción automática de audio con sonido si el usuario no ha interactuado primero con la página.

**Solución (`setupAutoplayHandlers`)**:
- Al inicializar, el reproductor registra listeners globales (`click`, `keydown`, `touchstart`).
- En la **primera interacción** del usuario en cualquier lugar de la aplicación:
  1. Verifica si la música debería estar sonando (no muteada y no reproduciendo).
  2. Si es así, inicia la reproducción (`play()` o `playRandom()`).
  3. Elimina inmediatamente los listeners para no consumir recursos innecesarios.
- Esto garantiza que la música comience lo antes posible de forma transparente para el usuario.

---

## 4. Efectos de Sonido (`SoundEffects`)

Ubicación: `src/core/SoundEffects.js`

A diferencia de la música, los efectos de sonido se generan dinámicamente utilizando la **Web Audio API**. Esto permite tener sonidos ligeros, de alta calidad y personalizables sin cargar archivos `.mp3` adicionales.

### Sonidos Disponibles
El sistema incluye varios tipos de sonidos pre-diseñados:
- **`Click`**: Sonido rápido y seco para botones.
- **`Hover`**: Pulso sutil de alta frecuencia para navegación.
- **`Success`**: Arpegio ascendente brillante (C5-E5-G5-C6).
- **`Error`**: Tono grave y disonante para acciones fallidas.
- **`Notification`**: Campana suave descendente.
- **`Transition`**: Barrido de frecuencia (*sweep*) para cambios de pantalla.

### Vinculación Automática (Auto-Binding)
Para evitar añadir código manualmente a cada botón de la interfaz, el `ScreenManager` ejecuta automáticamente el método `attachToSelectors` después de renderizar cualquier pantalla.
- **Selectores automáticos**: `button`, `a`, `.clickable`.
- **Efecto**: Añade sonidos de *hover* al entrar con el ratón y *click* al pulsar de forma transparente.

### API de Uso
Para reproducir sonidos manualmente desde cualquier parte del código JS:

```javascript
import { soundEffects } from './core/SoundEffects.js'

// Método genérico
soundEffects.play('success')

// Métodos específicos
soundEffects.playClick()
soundEffects.playTransition()
```

Para vincular un elemento generado dinámicamente que no entre en los selectores globales:
```javascript
soundEffects.attachToElement(miElementoDOM)
```

---

## 5. Componentes de UI

### Modal Genérico (`Modal.js`)
Un wrapper reutilizable para mostrar ventanas emergentes. Gestiona la estructura HTML básica del modal, cierre y superposición.

### Modal de Configuración (`Settings.js`)
Ubicación: `src/components/Settings.js`

Este componente construye el modal específico de opciones utilizando una plantilla HTML (`src/templates/settings.html`).

#### Flujo de Funcionamiento:
1. **Renderizado**:
   - Crea el modal usando `createModal`.
   - Inyecta el HTML de la plantilla.
2. **Inicialización de Valores**:
   - Itera sobre las filas de configuración (música, efectos, voces).
   - Lee el estado actual de `appState.settings` para establecer el valor de los sliders y checkboxes.
   - Aplica el estado visual inicial (ej. deshabilitar slider si está muteado).
3. **Manejo de Eventos**:
   - **Slider (Volumen)**: Escucha `input` y llama a `appState.updateSetting`.
   - **Checkbox (Mute)**: Escucha `change`.
     - Actualiza el estado visual (añade/quita clase `disabled`).
     - Llama a `appState.updateSetting`.

#### Sincronización
La UI no necesita suscribirse a cambios externos mientras está abierta, ya que es el único punto de entrada para modificar la configuración por parte del usuario. Sin embargo, al abrirse siempre refleja el estado verdadfero de `AppState`.

---

## 6. Añadir Nueva Música

El sistema soporta múltiples colecciones organizadas por carpetas:
1. Crear una subcarpeta en `public/assets/music/` (ej: `Mis Canciones`).
2. Colocar archivos `.mp3` dentro.
3. Crear un archivo `playlist.json` en esa subcarpeta con el listado de archivos:
```json
[
  "cancion1.mp3",
  "tema_2.mp3"
]
```
4. Añadir la opción al menú desplegable en `src/templates/settings.html`:
```html
<option value="Mis Canciones">Mi Colección</option>
```
