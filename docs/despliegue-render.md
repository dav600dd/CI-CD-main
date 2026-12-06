# Reto 8 · Despliegue en la nube con Render

Servicio: **Docker**, plan gratuito, `healthCheckPath: /health`.
La definición está en `render.yaml`, así que el servicio se puede crear como
_Blueprint_ o a mano con los mismos valores.

## Alta del servicio

1. Cuenta en Render y conexión con GitHub (`New → Blueprint` si se usa `render.yaml`,
   o `New → Web Service` eligiendo el repo y la rama `main`).
2. Runtime **Docker**: Render usa el `Dockerfile` del repositorio.
3. Health Check Path: `/health`.
4. Auto-Deploy: **After CI Checks Pass**.
5. Almacenamiento en memoria: no se configura ninguna base de datos.

## Comprobación de la publicación

```bash
curl https://NOMBRE.onrender.com/health    # {"status":"ok"}
curl https://NOMBRE.onrender.com/version   # {"sha":"<sha del commit>"} == git rev-parse HEAD
```

En el plan gratuito el servicio se suspende sin tráfico: la primera petición
puede tardar hasta un minuto y no es un error.

## Qué checks espera Render

Con _After CI Checks Pass_, Render espera **todos** los checks del commit, no solo
el job `quality`: `quality`, `integration` y `e2e` de `ci.yml`, más los de
`publish.yml` y `pages.yml`. Se puede ver en la pestaña **Checks** de cada commit.

## Fallo controlado y recuperación

Para provocar el fallo se cambia el `CMD` del `Dockerfile` a un fichero
inexistente (`src/servidor.js`) en una rama de ensayo. La imagen se construye,
el contenedor arranca y muere, y `/health` deja de responder. Recuperación:
`git revert HASH` en `main` (o _Rollback_ en Render) y volver a probar `/health`.
