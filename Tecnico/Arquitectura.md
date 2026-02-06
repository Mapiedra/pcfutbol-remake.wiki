# Arquitectura del proyecto

## 📐 Diagrama general

```
┌─────────────────────────────────────┐
│         index.html (entry)          │
└────────────────┬────────────────────┘
                 │
         ┌───────▼────────┐
         │   src/main.js  │
         │  (Inicializa)  │
         └───────┬────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
    ▼            ▼            ▼
┌────────┐  ┌──────────┐  ┌──────────┐
│AppState│  │ScreenMgr │  │ Screens  │
│(State) │  │(Renderer)│  │(Views)   │
└────────┘  └──────────┘  └──────────┘
    │            │            │
    └────────────┼────────────┘
                 │
         ┌───────▼────────┐
         │   DOM (HTML)   │
         └────────────────┘
```

## 🏛️ Estructura de carpetas

```
pcfubtol-remake/
├── public/                          # Archivos estáticos
│   ├── manifest.json               # Configuración PWA
│   └── icons/                      # Iconos para PWA
│
├── src/                            # Código fuente
│   ├── main.js                     # Entrada principal de la aplicación
│   ├── core/                       # Lógica central (AppState, ScreenManager)
│   ├── screens/                    # Componentes de pantalla
│   ├── components/                 # Web Components reutilizables
│   ├── services/                   # Servicios de lógica de juego
│   ├── utils/                      # Utilidades
│   └── styles/                     # Estilos CSS
│
├── wiki/                           # Documentación
├── data/                           # Datos del juego
├── index.html                      # HTML principal
├── package.json                    # Dependencias del proyecto
├── vite.config.js                  # Configuración de Vite
└── README.md                       # Readme del proyecto
```

## 🔄 Flujo de datos

```javascript
Usuario interactúa
        ↓
    Screen captura evento
        ↓
    Llama a appState.navigate()
        ↓
    AppState se actualiza
        ↓
    Emite evento de cambio
        ↓
    ScreenManager re-renderiza
        ↓
    Nueva Screen se renderiza
        ↓
    DOM se actualiza
```

## 🎯 Componentes clave

### AppState (Singleton)
**Propósito**: Almacenar el estado único de la aplicación.

**Responsabilidades**:
- Mantener estado centralizado
- Notificar cambios a suscriptores
- Persistir en sessionStorage
- Facilitar time-travel debugging

### ScreenManager (Renderer)
**Propósito**: Renderizar pantallas de forma dinámica.

**Responsabilidades**:
- Almacenar referencias a Screens
- Renderizar Screen actual
- Limpiar DOM antes de renderizar
- Pasar parámetros a Screens

### Screen Components
**Propósito**: Definir una vista/página del juego.

**Responsabilidades**:
- Crear elementos HTML
- Aplicar estilos
- Agregar event listeners
- Retornar elemento DOM

## 🔌 Patrón de extensión

### Agregar nueva pantalla

1. **Crear archivo** en `src/screens/`
2. **Registrar en main.js**
3. **Navegar desde otra pantalla**

## 🎓 Decisiones de arquitectura

| Decisión | Razón |
|----------|-------|
| Singleton AppState | Un solo estado de verdad |
| Screens como funciones | Composición sobre clases |
| Vanilla JS | Sin dependencias innecesarias |
| sessionStorage | Persistencia sin backend |
| CSS vanilla | Control total y rapidez |
