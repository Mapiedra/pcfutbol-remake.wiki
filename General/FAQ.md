# Preguntas frecuentes

## 🎮 General

### ¿Por qué recrear PC Fútbol 7?
PC Fútbol 7 fue un clásico de los 90s/2000s. Muchos queremos disfrutarlo sin emuladores obsoletos.

### ¿Es oficialmente licenciado?
No, es un fan project educativo. Respetamos derechos intelectuales.

### ¿Puedo jugar en mi teléfono?
Sí! Es responsive y se puede instalar como PWA en Android.

### ¿Necesito crear una cuenta?
No para v1.0. El juego funciona completamente offline.

### ¿Hay multiplayer?
Planeado para v2.0. Ahora es single-player.

---

## 💻 Desarrollo

### ¿Cuál es la tech stack?
- JavaScript Vanilla
- Vite (build)
- Vitest (testing)
- CSS3 puro

### ¿Por qué no React/Vue?
Para este proyecto, vanilla JS es suficiente y mantiene el bundle pequeño.

### ¿Puedo contribuir?
¡Claro! Lee la [Guía de desarrollo](../tecnico/guia-desarrollo.md).

### ¿Cómo reporto un bug?
Crea un [issue en GitHub](https://github.com/tu-usuario/pcfubtol-remake/issues) con:
- Pasos para reproducir
- Comportamiento esperado
- Comportamiento actual
- Screenshot si es posible

### ¿Cómo sugiero una feature?
Crea una [Discussion en GitHub](https://github.com/tu-usuario/pcfubtol-remake/discussions) describiendo tu idea.

### ¿Cuál es el estado del proyecto?
Mira el [Roadmap](./roadmap.md) para el roadmap completo.

---

## 🚀 Deployment

### ¿Dónde está alojado?
Actualmente en **Vercel**. El despliegue es automático con cada push a la rama `master`.

### ¿Es rápido?
Sí! Bundle de ~15 KB y carga en <1 segundo.

### ¿Funciona offline?
En v1.0 sí, totalmente. En v2.0 añadiremos service workers.

### ¿Qué navegadores soporta?
Todos los modernos (últimos 2 años):
- Chrome/Edge 120+
- Firefox 120+
- Safari 16+
- Opera 106+

---

## 🎯 Gameplay

### ¿Cómo empiezo a jugar?
1. Abre el juego
2. Selecciona equipo
3. Empieza a gestionar

### ¿Dónde guardo mi progreso?
Automáticamente en el navegador (localStorage).

### ¿Puedo exportar mis datos?
Planeado para futuras versiones.

### ¿Cuánto tiempo dura una temporada?
30 jornadas, ~1 hora jugando activamente.

### ¿Hay modos especiales?
En v1.0 solo liga. v1.5 añadirá copas.

---

## 📱 PWA

### ¿Qué es una PWA?
Progressive Web App. Se instala como app nativa.

### ¿Cómo instalo en Android?
1. Abre el juego en Chrome
2. Toca el menú (⋯)
3. "Instalar app"
4. Áptalo desde home

### ¿Cómo instalo en iPhone?
1. Abre en Safari
2. Toca compartir
3. "Añadir a pantalla de inicio"
4. Ápalo desde home

### ¿Funciona sin internet?
Sí, aunque en v1.0 los datos no se sincronizan.

---

## 🤝 Comunidad

### ¿Hay Discord?
[Link al servidor - completar cuando exista]

### ¿Cómo contactar a los creadores?
- GitHub Issues
- GitHub Discussions
- @usuario en Twitter/X

### ¿Pueden usar mi feedback?
Sí! Todo feedback es valuado y considerado.

### ¿Puedo pedir features?
Totalmente. Abre una Discussion. Si tiene apoyo, la priorizamos.

---

## ⚖️ Legal

### ¿Es legal?
Es un proyecto hecho por fans con fines educativos. Respetamos los derechos de autor y la propiedad intelectual.

### ¿Bajo qué licencia está?
El proyecto se distribuye bajo la licencia **CC BY-NC-SA 4.0** (Creative Commons Atribución-NoComercial-CompartirIgual 4.0 Internacional). Puedes usar, modificar y distribuir el código, siempre que sea sin fines comerciales, con atribución y manteniendo la misma licencia.

### ¿Puedo hacer mods?
¡Sí! De hecho, planeamos un sistema de mods en el futuro. Cualquier mod derivado del código original debe cumplir con la licencia del proyecto (CC BY-NC-SA 4.0).

### ¿Puedo monetizar mi versión o un mod?
No. La licencia (NC - NoComercial) prohíbe explícitamente cualquier uso comercial del código o de sus derivados.

---

## 🐛 Troubleshooting

### El juego no carga
1. Limpia caché (Ctrl+Shift+Del)
2. Intenta otro navegador
3. Abre la consola (F12) y busca errores
4. Reporta issue con el error

### Mis datos desaparecieron
localStorage fue limpiado. Intenta recuperar de backups de navegador.

### Lags/Stuttering
1. Cierra otras pestañas
2. Actualiza navegador
3. Prueba en otro dispositivo
4. Reporta especificaciones

### El sonido no funciona
1. Verifica volumen del sistema
2. Comprueba permisos del navegador
3. Prueba sin adblocker
4. Intenta otro navegador

---

## 📊 Estadísticas

### ¿Cuántas personas están jugando?
[Actualizar con Google Analytics]

### ¿Cuántas descargas?
[Actualizar con stats PWA]

### ¿Qué dispositivos son populares?
[Actualizar con analytics]

---

## 🎓 Para desarrolladores

### ¿Cómo empiezo a contribuir?
1. Lee la [Guía de desarrollo](../tecnico/guia-desarrollo.md)
2. Haz un fork del repositorio
3. Crea una rama para tu nueva funcionalidad (`feature/mi-feature`)
4. Envía un Pull Request

### ¿Qué pull requests se aceptan?
- Corrección de bugs
- Características del roadmap
- Mejoras en la documentación
- Refactorización de código
- Tests

### ¿Necesito un CLA (Acuerdo de Licencia de Contribuidor)?
No. Al enviar un Pull Request, aceptas que tu contribución se distribuya bajo la misma licencia del proyecto (CC BY-NC-SA 4.0).

### ¿Cuál es el proceso de revisión?
1. **Automático**: ESLint + Tests
2. **Manual**: Revisión de código por los mantenedores
3. **Feedback o Merge**: Se proporciona feedback o se fusiona el código.

---

## 💡 Ideas para mejoras

### ¿Cómo sugiero cambios en la arquitectura?
Abre una Discussion en GitHub para discutirlo con la comunidad.

### ¿Pueden usar mis sprites o assets?
¡Claro! Siempre y cuando aceptes que se distribuyan bajo la misma licencia del proyecto (CC BY-NC-SA 4.0).

### ¿Puedo hacer un sitio web para el juego?
¡Perfecto! Abre un issue para coordinar y asegurar que todo esté alineado.

---

¿No encontraste tu respuesta? 
👉 [Abre una Discussion](https://github.com/mapiedra/pcfutbol-remake/discussions)