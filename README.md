# Parrillada El Portón

Sitio web de la Parrillada El Portón, General Flores 333, Colonia del Sacramento, Uruguay.

Es un sitio estático: `index.html` y `privacidad.html`, con imágenes, videos y la carta en PDF dentro de `assets/`. No necesita compilación; se puede publicar tal cual en cualquier hosting.

- La carta está escrita en `index.html` (sección `#carta`). Si cambian los precios, hay que actualizarla ahí y reemplazar `assets/carta-el-porton.pdf`.
- Idiomas: español, portugués e inglés. Los textos se traducen en la lista `TEXTOS` del script; si cambiás un texto en español, cambialo también ahí. Los nombres de los platos llevan su traducción en `data-pt` y `data-en`. Se puede enlazar directo con `?lang=pt` o `?lang=en`.
- Los horarios están en la franja, en la sección "Cómo llegar", en los datos `ld+json` y en la constante `TURNOS` del script.
- Fotos y videos: reels y posteos de [@parrilladaelporton](https://www.instagram.com/parrilladaelporton/).

Sitio creado por [ZAJUX](https://www.zajux.com).
