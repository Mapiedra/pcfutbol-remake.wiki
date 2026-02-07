# Guía de Desarrollo - PC Futbol Remake

## Inicio rápido

### Instalar y ejecutar
```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo (http://localhost:3000)
npm run dev

# Build para producción
npm run build

# Vista previa de producción (puerto 4173)
npm run preview
```

---

## 📝 Estructura de Trabajo

Nuestro flujo de trabajo se centra en GitHub para garantizar la transparencia y la colaboración.

### Antes de Empezar

1.  **Busca o crea una tarea**: Todo trabajo debe estar asociado a un **[Issue en GitHub](https://github.com/mapiedra/pcfutbol-remake/issues)**. Busca si ya existe uno o crea uno nuevo para describir el bug o la funcionalidad.
2.  **Asígnatela**: Comenta en el issue o asígnatelo para que todos sepan que estás trabajando en ello.
3.  **Crea una rama**: Usa una nomenclatura clara, como `feature/nombre-feature` o `fix/nombre-bug`.

```bash
git checkout -b feature/nueva-pantalla-de-equipo
```

### Durante el Desarrollo

- **Haz commits pequeños y frecuentes**: Cada commit debe representar un paso lógico.
- **Usa mensajes de commit descriptivos**: Sigue la [convención de commits semánticos](https://www.conventionalcommits.org/). (ej. `feat:`, `fix:`, `docs:`).
- **Sincroniza tu rama**: Regularmente actualiza tu rama con los últimos cambios de `develop` para evitar conflictos grandes.

### Pull Request

Una vez que termines, crea un **Pull Request** hacia la rama `develop`.
- **Enlaza el Issue**: En la descripción del PR, añade `Closes #123` para que el issue se cierre automáticamente al hacer merge.
- **Pide revisiones**: Solicita una revisión de al menos un miembro del equipo.

---

## Cómo Agregar una Nueva Pantalla

### Paso 1: Crear el Componente
`src/screens/MiNuevaScreen.js`:
```javascript
import { appState } from '../core/AppState.js'
import { screenManager } from '../core/ScreenManager.js'

export function MiNuevaScreen(params) {
  const container = document.createElement('div')
  container.className = 'screen mi-nueva-screen'
  container.innerHTML = `<h1>Mi Nueva Pantalla</h1>`
  
  return container
}
```

### Paso 2: Registrar en `main.js`
```javascript
import { MiNuevaScreen } from './screens/MiNuevaScreen.js'

screenManager.registerScreen('miNuevaScreen', MiNuevaScreen)
```

### Paso 3: Navegar desde otra pantalla
```javascript
appState.navigate('miNuevaScreen')
screenManager.render()
```

---

## 🗺️ Roadmap y Tareas

La planificación del proyecto se gestiona de forma transparente a través de GitHub. Para ver el estado actual del desarrollo, las próximas características y las tareas pendientes, por favor consulta nuestro **[Roadmap del Proyecto](../general/roadmap.md)**.

---

## 💬 Contacto y Contribuciones

Este es un proyecto impulsado por la comunidad. La mejor forma de contactarnos y contribuir es a través de GitHub:

- **[Discussions](https://github.com/mapiedra/pcfutbol-remake/discussions)**: Para preguntas, ideas y debate general.
- **[Issues](https://github.com/mapiedra/pcfutbol-remake/issues)**: Para reportar bugs o proponer tareas específicas.
- **[Pull Requests](https://github.com/mapiedra/pcfutbol-remake/pulls)**: Si quieres contribuir con código.

¡Toda ayuda es bienvenida!

---

*Para más detalles sobre la arquitectura, estilos, testing y otros aspectos técnicos, por favor, sigue explorando los documentos de esta Wiki.*
