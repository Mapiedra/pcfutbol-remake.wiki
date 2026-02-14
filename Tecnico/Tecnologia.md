# Stack Tecnológico

## 🏗️ Frontend

### Core
- **JavaScript ES6+** - Lenguaje principal
- **Vite** - Build tool ultrarrápido
- **jQuery** - Manipulación DOM

### Diseño
- **Mobile-First**: El diseño se centra primero en dispositivos móviles para garantizar una experiencia de usuario óptima.
- **Responsive Design**: La interfaz se adapta a cualquier tamaño de pantalla, desde teléfonos hasta monitores de escritorio, garantizando la presencia en todos los dispositivos.
- **PWA (Progressive Web App)**: Instalable para una experiencia nativa y sin conexión.

### Styling
- **CSS3** - Sin preprocesadores (vanilla CSS)
- **Flexbox + Grid** - Layout responsive
- **CSS Variables** - Tematización dinámica

### Testing
- **Vitest** - Framework de testing rápido

## 🔧 Herramientas de desarrollo

- **ESLint** - Linting y code style
- **Terser** - Minificador de JavaScript
- **vite-plugin-pwa** - Generación de Service Worker y manifiesto PWA
- **@vitejs/plugin-basic-ssl** - Plugin de Vite para SSL

```json
{
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview",
  "lint": "eslint src --ext .js",
  "test": "vitest",
  "test:watch": "vitest --watch",
  "test:coverage": "vitest --coverage"
}
```
