# 🌍 Guía de despliegue y entornos

## Estructura de ramas

El proyecto utiliza un flujo de despliegue continuo basado en ramas:

```
master (Producción) ← Rama principal, despliegue automático
develop (Desarrollo) ← Integración de nuevas características
```

## Entornos de Vercel

### 🚀 Producción (rama master)
- **URL**: [https://pcfutbol-remake.vercel.app/](https://pcfutbol-remake.vercel.app/)
- **Proceso**: Automático al hacer `push` o `merge` a `master`.
- **Configuración**:
  - `VITE_APP_ENV=production`
  - `VITE_LOG_LEVEL=error`

### 🧪 Vista previa (Pull Requests)
- **Proceso**: Cada Pull Request genera una URL de vista previa única en Vercel.
- **Propósito**: Revisar cambios antes de integrarlos en la rama principal.

---

## ⚙️ Variables de Entorno

### Configuración Local
Para desarrollo local, crea un archivo `.env.local`:

```
VITE_APP_ENV=development
VITE_LOG_LEVEL=debug
```

### Acceso desde el código
Puedes acceder a la configuración importando el objeto `CONFIG`:

```javascript
import { CONFIG } from './config.js'

if (CONFIG.isProd) {
  // Lógica solo para producción
}
```

---

## 🛠️ Proceso de Publicación

1.  **Desarrollo**: Realiza tus cambios en una rama específica (`feature/...` o `fix/...`).
2.  **Pull Request**: Abre un PR hacia la rama `master` (o `develop` si se usa integración previa).
3.  **Validación**: Vercel generará una *Preview URL*. Verifica que todo funciona correctamente.
4.  **Despliegue**: Al fusionar (merge) en `master`, el sistema desplegará automáticamente la nueva versión en el dominio principal.

## Troubleshooting

### Errores en el Build
Si el despliegue falla en Vercel:
1. Verifica que `npm run build` funciona localmente.
2. Comprueba que todas las dependencias están en `package.json`.
3. Revisa los logs de la consola en el panel de Vercel.

---

## ✅ Checklist de Despliegue

- [ ] ¿Pasan los tests localmente (`npm test`)?
- [ ] ¿El build es exitoso (`npm run build`)?
- [ ] ¿Se han actualizado las versiones en `package.json` si es necesario?
- [ ] ¿Las variables de entorno están configuradas en el dashboard de Vercel?
