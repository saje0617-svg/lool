# Recordar vencimientos (PWA)

Archivos de la app:
- index.html  (la app)
- manifest.json  (nombre, colores e íconos)
- sw.js  (permite que abra sin internet)
- icons/  (íconos de la app)

## Publicar en GitHub Pages (gratis)
1. Crea una cuenta en github.com y un repositorio nuevo, público, llamado `vencimientos`.
2. En el repositorio: "Add file" > "Upload files". Sube TODO el contenido de esta carpeta
   (index.html, manifest.json, sw.js y la carpeta icons) y pulsa "Commit changes".
3. Ve a Settings > Pages. En "Branch" elige `main` y la carpeta `/ (root)`. Guarda.
4. Espera 1 a 2 minutos. La página muestra tu dirección:
   https://TU-USUARIO.github.io/vencimientos/

## Instalar en el celular
- Android: abre la dirección en Chrome, menú de tres puntos > "Instalar app".
- iPhone: ábrela en Safari, botón Compartir > "Añadir a pantalla de inicio".

## Cómo comprobar que funciona (criterios de la HU 1)
1. Aparece el ícono en la pantalla de inicio y abre a pantalla completa, sin barra del navegador.
2. Agrega un vencimiento, activa el modo avión y abre la app: debe abrir y mostrarlo.

## Si cambias algo
Edita el archivo, súbelo de nuevo y cambia VERSION en sw.js (de 'v1' a 'v2')
para que los celulares descarguen la versión nueva.
