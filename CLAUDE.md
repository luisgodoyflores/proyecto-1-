# Undercut — instrucciones para Claude Code

Marca chilena de ropa, accesorios y relojes para hombre inspirada en el automovilismo.
**Bajada:** "Avanza con la ayuda de tu box". El dueño es CEO de una empresa de innovación (sustentabilidad y seguridad en minería); escribe en español de Chile. Responde y escribe todo el contenido en español.

Lee `docs/HANDOFF.md` antes de cambiar algo: tiene el contexto completo, las decisiones tomadas, los diagramas y el backlog.

## Estructura
- `VISION_DE_NEGOCIO.md` — visión de negocio (escrita para la marca de trabajo "TORQUE"/"Pit Lane"; el nombre final es **Undercut**).
- `undercut-web/index.html` — tienda web completa en un solo archivo (HTML + CSS + JS sin dependencias). Fotos en `undercut-web/img/` (`img/p/` personas con ropa, `img/a/` personas con relojes y accesorios).
- `marca/undercut-identidad.html` — manual de marca. `marca/undercut-isotipo-{negro,marfil,rojo,burdeos}.svg` — isotipo vectorial.
- `marca/undercut-relojes.html` — diseño de los 3 relojes.
- `marca/pit-lane-*.html`, `marca/chasis-logo.html` — propuestas descartadas; solo historial, no editar.

## Cómo ver la web
Abre `undercut-web/index.html` en un navegador. La navegación usa anclas (`#inicio`, `#relojes`, `#pole-chrono`, `#ropa`, `#accesorios`, `#nuevo`, `#sale`, `#ayuda`, `#box-spirit`, `#tiendas`). No hay build ni servidor.

## Reglas de marca (no romper)
- Colores: Rosso Box `#CC0A14`, Carbono `#0F0F0F`, Plata `#C7CACC`, Marfil `#F6F4EF`; acento Giallo Pole `#FFF200` (máx. 10% de una pieza).
- Tipografías: Exo 2 Black Italic (títulos de marca), IBM Plex Sans (textos), IBM Plex Mono (datos y bajada).
- Isotipo: monoplaza de Gran Premio de los años 50 (ilustración con licencia comprada por el dueño, vectorizada). En la web es la función `car()` (versión completa) y `carS()`/`badgeUC()` (versión compacta para tamaños pequeños).
- En la ropa el isotipo va **pequeño en el pecho** (4–5 cm), como el avión de Ferouch.
- Nunca usar nombres, logos ni formas distintivas de Ferrari, Rolex, TAG Heuer, Ferouch u otras marcas. Nada de escudo amarillo con caballo ni fondo amarillo con insignia roja y negra.
- No inventar textos de otras marcas en imágenes generadas; revisar cada foto antes de usarla.

## Convenciones del código web
- Datos en JS: `WATCHES` (3 relojes con variantes y `photos`), `PRODUCTS` (ropa y accesorios; `img` = foto en `img/`, `art` = dibujo SVG de respaldo), `ART` (dibujos SVG de prendas).
- Cada color va como token CSS en `:root`; mantener modo oscuro.
- Al agregar una foto nueva: guardarla en `undercut-web/img/` (subcarpeta según tipo) y referenciarla con ruta relativa.
- Precios en CLP con `toLocaleString('es-CL')`; 6 cuotas sin interés; despacho gratis sobre $59.990.

## Git
- Trabajo en ramas `claude/...`; PR abierto: https://github.com/luisgodoyflores/proyecto-1-/pull/1
- Mensajes de commit en español.
