# Mi Restaurant — demo MVP para restaurantes

Página demo para ofrecer como MVP a restaurantes: Mi Restaurant, especialidades en carnes a la parrilla y cocina tradicional de Caracas. Muy visual, profesional y sobria.

- **Ubicación:** Centro Comercial Santa Fe, Av. José María Vargas, Caracas 1080, Miranda (verificada desde el enlace de Google Maps del brief).
- **Reservas:** botón de WhatsApp con mensaje prellenado. En la demo apunta al WhatsApp de JP Solutions (`wa.me/jpsolutions`); al venderla a un restaurante real se cambia por el número del restaurante.
- **Sin datos inventados:** sin precios, horarios ni teléfono del restaurante.

## Construcción

- Un solo archivo (`index.html`, autocontenido, sin backend). La página funciona tal cual en cualquier hosting estático.
- Marco propio JP (`local-landing-jp`): clase `lugar`, modo calmo, cero WebGL, fotos reales en WebP, SEO · GEO · AEO (JSON-LD `Restaurant` + `FAQPage` idéntico al FAQ visible).
- Detector Impeccable: 0 hallazgos.

## Despliegue

Importar el repositorio en Vercel como sitio estático (o cualquier hosting estático). Para una URL profesional, conectar un subdominio propio (por ejemplo, `mi-restaurant.jpsolutions.online`).

## Enlace de la demo en Muse

https://muse.ai/s/mi-restaurant-xkl6xjxlq8duxzxs/WAhmSp7Ql449ExsF8GSGgoxiaxb-WDhDhHMuV3icx2g

## Opiniones — reseñas de Google en vivo (30 nov 2026)

- Sección «Opiniones» entre el menú destacado y las reservas: tira horizontal de tarjetas que se desplaza sola de derecha a izquierda, unas 4 visibles en escritorio (menos en pantallas angostas), ciclo de 90 segundos, con pausa al pasar el cursor o enfocar y botón de pausa/reanudar; sin movimiento automático si el sistema pide movimiento reducido.
- Tarjetas compactas: el texto se recorta a 6 líneas con puntos suspensivos y la fila Ambiente · Comida · Servicio cabe en una sola línea.
- Lectura en vivo: en cada visita la página consulta directamente la hoja de Google «Reviews» (endpoint gviz, sin clave ni inicio de sesión; la hoja es visible con el enlace) y selecciona las 15 reseñas con texto más recientes más las 5 sin texto más recientes del local (filtro por columna título = «Mi Restaurante», orden por estrellas y fecha), 20 tarjetas; el encabezado muestra el puntaje y el total de reseñas de la hoja. Las 20 tarjetas incrustadas en el HTML quedan como respaldo: si la hoja no responde en 8 segundos, la página muestra la copia guardada.
- Hoja: «Reviews», ID `1f0LRmYpnFmrkakZCc3Io-MaacufkglGM`, pestaña Sheet1 (gid `1773170214`). Para otro cliente solo cambian el ID de la hoja, el gid y el nombre del local, definidos como constantes al inicio del script de la sección.
- Nota de fidelidad al dato: en la hoja, dos reseñas de la copia guardada (Nuria Materán y Fred Fer) no traen valores de Ambiente/Comida/Servicio; en vivo su tarjeta no muestra esa fila.
- Distintivo de nivel (2 dic 2026): cada tarjeta muestra en su esquina superior derecha solo el icono de medalla del nivel de Guía Local de Google de quien escribió la reseña (columna X de la hoja: 1–3 Bronce, 4–6 Dorado, 7–8 Plata), con el nivel y el metal en el tooltip; bronce cobre oscuro y dorado amarillo vivo, bien distintos. La consulta en vivo pide la columna X y las 20 de respaldo llevan el nivel real de cada persona; si el nivel es N/A o vacío, la tarjeta queda sin distintivo.
