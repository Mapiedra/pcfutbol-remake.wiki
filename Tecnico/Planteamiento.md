# Planteamiento de desarrollo

## 📋 Filosofía del proyecto

### Principios fundamentales

1.  **Simplicidad**: Código legible y mantenible, sin exceso de abstracción.
2.  **Modularidad**: Componentes independientes, bajo acoplamiento y alta cohesión.
3.  **Performance**: Bundle pequeño, carga rápida y foco en la experiencia de usuario.
4.  **Accesibilidad**: Compatible con navegadores modernos, PWA y diseño adaptativo (Mobile-friendly).
5.  **Escalabilidad**: Arquitectura preparada para crecer y facilitar la adición de nuevas características.

---

## 🗺️ Planificación y Prioridades

La planificación del proyecto, incluyendo las etapas de desarrollo y la priorización de tareas, se gestiona de forma abierta y dinámica. Para conocer los detalles más actualizados, por favor, consulta nuestro **[Roadmap del Proyecto](./8.‐Roadmap.md)**.

Este enfoque nos permite ser flexibles y adaptar nuestras prioridades basándonos en las necesidades de la comunidad y del proyecto.

---

## 🛠️ Metodología

### Workflow

Nuestro flujo de trabajo se centra en GitHub para asegurar un proceso claro y colaborativo:

1.  **Creación o selección de un Issue** en GitHub.
2.  **Creación de una rama** a partir de `develop` (ej. `feature/nombre-feature`).
3.  **Desarrollo local** (`npm run dev`).
4.  **Ejecución de tests** (`npm run test`).
5.  **Creación de un Pull Request** hacia `develop`.
6.  **Revisión de código** por parte de otro miembro del equipo.
7.  **Merge** a `develop`.
8.  El **deploy a producción** se gestiona a través de merges a la rama `main`.

### Commit Messages

Seguimos la convención de [Commits Semánticos](https://www.conventionalcommits.org/en/v1.0.0/):
```
feat: Agregar sistema de equipos
fix: Corregir bug en navegación
docs: Actualizar README
style: Formatear código
refactor: Simplificar AppState
test: Agregar tests para ScreenManager
chore: Actualizar dependencias
```

---

## 🚫 Fuera del Alcance (Por Ahora)

Para mantenernos enfocados en el núcleo del juego, las siguientes características están fuera del alcance de la versión inicial:

-   Backend con API REST y base de datos centralizada (se evaluará para v2.0+).
-   Sistema de autenticación y cuentas de usuario (se evaluará para v2.0+).
-   Monetización.
-   Versiones nativas para escritorio o móvil (se evaluará para v3.0+).

---

## 🔐 Garantías de Calidad

-   Linting (ESLint) se ejecuta antes de cada commit.
-   Se requiere una cobertura de tests unitarios superior al 80%.
-   Todo Pull Request debe ser revisado por al menos un miembro del equipo.
-   El build del proyecto debe completarse sin errores.
-   La documentación relevante debe ser actualizada con cada cambio significativo.

---

## 📈 Métricas de Éxito

| Métrica | Objetivo |
|---|---|
| Bundle size (gzipped) | < 25 KB |
| Lighthouse Score (Performance) | > 95 |
| Cobertura de Tests | > 80% |
| Documentación | Completa y actualizada |
| Issues abiertos (bugs) | Mínimos, con alta velocidad de resolución |
