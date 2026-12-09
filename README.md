# Family Session 2027 · Gustavo Carrión Photography

Landing page de las sesiones de fotos familiares 2027 (del 6 de enero al 31 de marzo).

## Archivos

- `index.html`: toda la página en un solo archivo (textos, estilos y cotizador).
- Los estilos y el cotizador están dentro de `index.html` (en `<style>` y `<script>`).
- `assets/`: tus fotos.

## Logo

El logo ya está dentro de `index.html` (menú, pie de página e ícono de la pestaña). En `assets/` también están los archivos sueltos: `logo.png`, `logo-blanco.png`, `logo-horizontal.png`, `logo-horizontal-blanco.png` y `favicon.png`.

## Fotos

Las fotos están en `assets/` y la página las carga desde ahí:

| Archivo | Dónde aparece |
|---|---|
| `familia.jpg`, `papa-hijo.jpg`, `mama-hija-mascota.jpg` | Galería de la portada |
| `gustavo.jpg` | "Hola, soy Gustavo" |
| `beso.jpg` y todo `assets/galeria/` | Slideshow de trabajos |

## Slideshow de trabajos

La sección con la frase "Las risas de hoy…" muestra 25 fotos de estudio. Cada foto dura 3 segundos y tiene un zoom suave. Arriba a la derecha hay un contador (por ejemplo "3 / 25") con una barra de avance. Se puede pasar con las flechas, con el teclado o deslizando con el dedo en el celular. Se detiene si pasas el mouse por encima y solo corre cuando la sección se ve en pantalla. Las fotos se cargan una por una, a medida que van a aparecer, para que la página abra rápido.

Para agregar una foto: súbela a `assets/galeria/` (de unos 1600 px en el lado largo) y copia uno de los bloques `<figure class="slide" data-img="...">` en `index.html`, cambiando la ruta y la descripción. Después actualiza el total en el contador (`/ 25`).

Para cambiar la duración, edita `const DUR = 3000;` en el `<script>` (en milisegundos).

## Cotizador

La sección "Arma tu sesión" calcula el total con paquete, personas, mascotas y extras. Si cambias precios, cámbialos en `index.html` en dos lugares: en los textos de los paquetes y en el bloque `PRICES` dentro de `<script>`, al final del archivo.

## Publicar con GitHub Pages

1. Sube estos archivos a un repositorio de GitHub.
2. En el repositorio, entra a **Settings → Pages**.
3. En **Source**, elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
4. En uno o dos minutos la página queda publicada en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Cambiar precios o textos

Abre `index.html` y busca el texto que quieres cambiar, por ejemplo `157`. Los enlaces de reserva, WhatsApp e Instagram también están ahí.

Tipografías: League Spartan (títulos) y Lato (texto).
Colores: fondo blanco, texto `#403d39`, secundario `#ccc5b9`; acentos `#2a9d8f` `#e9c46a` `#f4a261` `#e76f51`.
