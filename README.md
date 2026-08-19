# VÉRTICE — Estudio Web

Portafolio de VÉRTICE, estudio de diseño y desarrollo web.

Sitio estático de una sola página: HTML con CSS y JavaScript en línea, sin dependencias
externas ni build step.

## Estructura

```
web/
  index.html          El portafolio completo
  assets/favicon.svg
scripts/serve.ps1     Servidor local de desarrollo (PowerShell)
vercel.json           Configuración de despliegue
```

## Desarrollo local

No requiere Node ni Python. Desde la raíz del repo:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "scripts/serve.ps1" -Port 3001
```

Luego abrir http://localhost:3001

## Datos de contacto

Están al inicio del bloque `<script>` en [`web/index.html`](web/index.html):

```js
const waNumber = "584129091889";
```

y el correo en el `href` de `#mailBtn`. Cambiar ahí actualiza a la vez el botón de la
barra, el del menú móvil y el de la sección de contacto.

## Funcionalidad

- **Menú móvil**: bajo 760px la navegación horizontal se sustituye por un panel lateral
  accesible (`aria-modal`, `aria-expanded`), que bloquea el scroll de fondo y cierra con
  ESC, con clic fuera o al elegir un destino.
- **Navegación por anclas**: desplazamiento suave con `scroll-margin-top` para que el
  header sticky no tape el título de la sección.
- **Enlace activo**: la navegación resalta la sección que se está viendo, vía
  `IntersectionObserver`.
- **Tarjeta 3D**: reacciona al ratón y al tacto.
- **Reveal al hacer scroll**: las secciones aparecen al entrar en viewport.
- **Movimiento reducido**: con `prefers-reduced-motion` se desactivan el tilt, las
  transiciones y el scroll animado.

## Despliegue

Conectado a Vercel vía la integración de GitHub: cada push a `main` publica
automáticamente. El directorio público es `web/`, definido en `vercel.json`.

## Pendiente

Los tres ejemplos de la sección "Lo que podemos crear" son maquetas decorativas, no
proyectos reales. Sustituirlos por trabajos propios cuando los haya.
