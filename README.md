# Mis Finanzas

App de finanzas personales (PWA). Funciona sin internet y se instala como app.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `mis-finanzas`).
2. Sube TODO el contenido de esta carpeta a la raíz del repositorio (index.html, manifest.webmanifest, sw.js, icons/, vendor/).
3. En el repositorio: Settings > Pages > Source: "Deploy from a branch" > Branch: main, carpeta /(root) > Save.
4. Espera 1 o 2 minutos. Tu app quedará en https://TU-USUARIO.github.io/mis-finanzas/

## Instalarla como app
- Android (Chrome): menú ⋮ > "Instalar app" o "Agregar a pantalla de inicio".
- iPhone (Safari): botón Compartir > "Agregar a pantalla de inicio".
- Computador (Chrome o Edge): ícono de instalar en la barra de direcciones.

## Tus datos
Se guardan en el navegador de cada dispositivo (localStorage). Usa "Copia de seguridad" en Inicio para descargarlos o pasarlos a otro dispositivo.
Si cambias el código, sube la versión: cambia `V='finanzas-v1'` en sw.js a `finanzas-v2` para que los celulares reciban la actualización.
