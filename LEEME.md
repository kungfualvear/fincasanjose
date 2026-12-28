# Finca San José — landing page

Subí `index.html` y la carpeta `img/` juntos a cualquier hosting.

## Fotos
- `img/fotos/` tiene las versiones grandes y `img/fotos/mini/` las miniaturas de la galería.
- La portada usa `img/portada-800.webp` y `img/portada-1600.webp`.
- Para cambiar una foto, reemplazá el archivo grande y su miniatura con el mismo nombre, y revisá su texto `alt`.
- Para sumar una, copiá una línea `<li>` de la galería y cambiá el número y el `alt`.
  `class="destacada"` la muestra antes de tocar "Ver las fotos".
- No se publicaron `foto_025` y `foto_033` (hay personas reconocibles). La `foto_017` está recortada por el mismo motivo.

## Al tener dominio
Poné la URL completa en `og:image` y agregá `<link rel="canonical">` y `og:url`.

## Pendiente
Precios, reglas, Instagram y Facebook, logo y dominio.

## Horario
"Abierto / Cerrado" usa la hora del servidor, en zona America/Argentina/Mendoza. Si abrís el archivo
directo desde la compu, usa la hora del equipo solo como vista previa. Si cambia el horario, actualizalo
en los textos, la descripción, los datos estructurados y el script (ABRE / CIERRA).

## Mapa
MapLibre GL JS (en `vendor/maplibre/`, licencia incluida) con teselas de OpenFreeMap, sin clave ni registro.
El estilo y los colores están en la función `estilo()` de `index.html`. El marcador es `img/marcador.webp`.
El mapa necesita que la web se sirva desde un hosting (abriendo el archivo directo no carga), y el servidor
tiene que entregar los `.mjs` como JavaScript. La atribución de OpenStreetMap es obligatoria: no la saques.
