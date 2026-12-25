# RetroVulcano · retrovulcano.com

Página de redirección de **retrovulcano.com** a la web principal, [retrovulcano.es](https://retrovulcano.es/).

## Qué hace

- Muestra el logo de RetroVulcano y el aviso del cambio de dirección.
- Redirige automáticamente a `https://retrovulcano.es/` a los 5 segundos, con barra de progreso y cuenta atrás.
- Ofrece el botón **IR AHORA** para saltar sin esperar.

## Tecnología

Una sola página estática (`index.html`) con HTML, CSS y JavaScript, sin dependencias de compilación.

- Logo e icono incrustados en el propio archivo (base64).
- Tipografía [Rajdhani](https://fonts.google.com/specimen/Rajdhani), cargada desde Google Fonts.
- Diseño adaptable a móvil.
- Si el usuario tiene activada la reducción de movimiento, la barra de progreso no se anima.
- La redirección está declarada también con `meta refresh`, por si JavaScript está desactivado.

## Indexación

La página pide a los buscadores que no la indexen (`noindex, nofollow`).

## Publicación en GitHub Pages

1. Sube `index.html` y `README.md` a la raíz del repositorio.
2. En **Settings → Pages**, publica desde la rama `main`, carpeta `/ (root)`.
3. En **Custom domain**, indica `retrovulcano.com` y activa **Enforce HTTPS** cuando esté disponible.

## Cómo cambiar el destino o el tiempo

En `index.html`:

- **Destino:** sustituye `https://retrovulcano.es/` en todas sus apariciones, y también el texto visible `retrovulcano.es`.
- **Tiempo:** cambia a la vez el `meta refresh` (`content="5;…"`), la animación (`cargar 5s`), la variable `n=5` y el texto inicial `REDIRIGIENDO EN 5 S`.

## Autor

David · RetroVulcano
