# Undercut — informe de traspaso

Informe para continuar el proyecto en Claude Code: qué existe, qué se decidió y por qué, y qué falta.
Fecha: diciembre 2026.

---

## 1. Resumen

**Undercut** es una marca chilena de ropa, accesorios y relojes para hombre inspirada en el automovilismo, con la tienda Ferouch (Chile, marca de aviación "Flying Spirit") como referencia de modelo de negocio.

- **Nombre:** Undercut, la jugada de entrar primero a boxes para salir adelante.
- **Bajada:** "Avanza con la ayuda de tu box".
- **Cliente:** hombre de 28 a 55 años, ABC1/C2, profesional, aficionado a los autos.
- **Productos:** ropa (polos, camisas, poleras, polerones, chaquetas, jockeys), accesorios (cinturones, billeteras, colleras, corbatas, bolsos, lapicera, llavero) y una línea de 3 relojes.

## 2. Inventario de entregables

| Archivo | Qué es | Estado |
|---|---|---|
| `VISION_DE_NEGOCIO.md` | Visión, misión, valores, cliente, portafolio, modelo de negocio, hoja de ruta, KPIs, riesgos | Escrito con el nombre de trabajo TORQUE/Pit Lane; **falta actualizarlo a Undercut** |
| `undercut-web/index.html` | Tienda web completa (prototipo, un solo archivo) | Vigente |
| `undercut-web/img/` | Fotos de producto y con personas | Vigente |
| `marca/undercut-identidad.html` | Manual de marca | Vigente |
| `marca/undercut-isotipo-*.svg` | Isotipo vectorial en 4 colores | Vigente |
| `marca/undercut-relojes.html` | Diseño de la trilogía de relojes | Vigente |
| `marca/pit-lane-*.html`, `marca/chasis-logo.html` | Propuestas descartadas | Solo historial |

Versiones publicadas (privadas, del dueño):
- Tienda web: https://claude.ai/artifact/H3sKMhVmCJa78xeizhrLb1
- Manual de marca: https://claude.ai/artifact/7CvAN9eti93AJFDMiK7ZxE
- Diseño de relojes: https://claude.ai/artifact/NWf7hyYwwBotki7tSnaWFz

## 3. Historial de decisiones

```mermaid
flowchart LR
  A[TORQUE<br/>nombre de trabajo] --> B[Pit Lane<br/>logo verde y luego rojo]
  B -->|existe Pit Lane Clothing<br/>en Australia| C[Chasis<br/>monograma de riel]
  C -->|Camper usa 'Chasis'<br/>en calzado| D[Undercut]
  D --> E[Bajada: 'Gana con la ayuda de tu box']
  E --> F[Bajada final: 'Avanza con la ayuda de tu box']
  D --> G[Isotipo: GT de perfil] --> H[Deportivo 3/4 en trazos] --> I[Monoplaza años 50<br/>ilustración con licencia]
```

| Decisión | Motivo |
|---|---|
| Descartar **Pit Lane** | Pit Lane Clothing (Australia, pitlaneclothing.com) vende ropa, relojes y equipaje con el mismo concepto y monograma "PLC". |
| Descartar **Chasis** | Camper vende una línea de calzado "Chasis" en Chile (misma clase 25). |
| Elegir **Undercut** | No se encontraron marcas de ropa con ese nombre; falta confirmarlo en INAPI. |
| Rojo escudería como color principal | Pedido del dueño (inspiración Ferrari y TAG Heuer), sin usar sus símbolos. |
| Amarillo **Giallo Pole** como acento | Pedido del dueño; se renombró para no usar "Giallo Modena" (asociado a Ferrari). |
| Isotipo = monoplaza años 50 | El dueño compró la licencia de una ilustración de banco de imágenes. Se vectorizó. |
| Logo pequeño en el pecho | Como el avión de Ferouch: discreto, 4–5 cm. |
| Web estilo editorial, con personas | Pedido del dueño, siguiendo a Ferouch (tienda) y Rolex (fichas de reloj). |

## 4. Identidad de marca

```mermaid
flowchart TB
  M[Undercut] --> ISO[Isotipo<br/>monoplaza años 50]
  M --> LOGO[Logotipo<br/>UNDERCUT itálica, corte inferior<br/>+ línea roja que baja y sube]
  M --> TAG[Bajada<br/>AVANZA CON LA AYUDA DE TU BOX]
  ISO --> ISOC[Isotipo compacto<br/>silueta en círculo, para menos de 3 cm]
  ISO --> ISOS[SVG negro, marfil, rojo, burdeos]
  LOGO --> H[Composición horizontal]
  LOGO --> V[Composición vertical]
```

- **Colores:** Rosso Box `#CC0A14`, Carbono `#0F0F0F`, Plata cromo `#C7CACC`, Marfil `#F6F4EF`, Giallo Pole `#FFF200` (acento). Versión clásica: burdeos `#6B1D17` sobre crema `#ECE3D3`.
- **Tipografías (Google Fonts):** Exo 2 Black Italic, IBM Plex Sans, IBM Plex Mono.
- **Tamaños mínimos:** logotipo 30 mm / 120 px; isotipo 10 mm bordado / 24 px.
- **Prohibido:** deformar, cambiar colores, quitar el corte del logotipo, usar sobre fondos de poco contraste, fondo amarillo con insignia roja y negra.

## 5. Arquitectura de la tienda web

Un solo archivo `undercut-web/index.html`, sin dependencias salvo Google Fonts. Navegación por ancla (`location.hash`), cada vista es un `<div class="view" data-view="...">`.

```mermaid
flowchart TB
  H[Encabezado blanco<br/>logo pequeño + menú] --> I[#inicio]
  H --> N[#nuevo] & R[#relojes] & RO[#ropa] & AC[#accesorios] & S[#sale] & BS[#box-spirit] & T[#tiendas]
  R --> P1[#pole-chrono] & P2[#paddock-gt] & P3[#box-square]
  F[Pie] --> AY[#ayuda]
  I --> C[Carro lateral]
```

**Portada (`#inicio`):** foto principal a pantalla completa · categorías con personas · bloque Gran Turismo · Lo más nuevo · foto ancha "Hecho para quienes viven la pista" · La gente Undercut · bloque Línea Taller · Relojes con fotos en la muñeca · Comunidad · Club.

**Piezas del código (JS):**

| Pieza | Qué hace |
|---|---|
| `car(body, detail, accent)` | Isotipo completo (ruta vectorial `CARD`, 200×88). |
| `carS(body, accent)`, `badgeUC(bg, fg, ring)` | Silueta simplificada (`CARS`) y círculo compacto. |
| `wordmark(fg, accent, h)` | Logotipo con máscara del corte inferior. |
| `WATCHES` | 3 relojes: datos, especificaciones, variantes de color, `photos`, función de dibujo (`pole`, `paddock`, `square`). |
| `PRODUCTS` | 20 productos de ropa y accesorios (+3 relojes). `img` = foto, `art` = dibujo de respaldo, `old` = precio anterior (Sale). |
| `ART` | Dibujos SVG de prendas y accesorios. |
| `renderGrid`, `card`, `route`, `renderCart` | Catálogo con filtros y orden, tarjetas, rutas, carro. |

Fotos: `img/*.jpg` (producto), `img/p/` (personas con ropa), `img/a/` (personas con relojes y cinturón).

## 6. Productos

**Relojes:**

| Ref | Nombre | Tipo | Precio objetivo |
|---|---|---|---|
| UC-01 | Pole Chrono | Cronógrafo 40 mm, bisel taquimétrico, esfera panda | $1.290.000 |
| UC-02 | Paddock GT | Brazalete integrado 39 mm, esfera textura de neumático | $890.000 |
| UC-03 | Box Square | Cronógrafo cuadrado 39 mm, franja de carrera | $1.090.000 |

Tomados como tipologías (no copias) del Daytona, Land-Dweller y Monaco. Precios y especificaciones son objetivos de diseño, sin cotizar.

**Ropa y accesorios:** ver `PRODUCTS` en `index.html`. Precios entre $19.990 y $219.990 (referenciales).

## 7. Cómo se generaron las imágenes (Canva)

Las fotos son **generadas con Canva**, no fotografía real. Flujo usado:
1. Dibujar la prenda o el reloj en SVG y exportarlo a PNG (Playwright).
2. Subirlo a Canva (`create-upload-url` + POST de los bytes).
3. `generate-image` con el PNG como `imageReferences`.
4. Canva solo entrega miniaturas de 200 px; para más resolución se inserta la imagen en una página de un diseño de Canva (diseño "Fotos de producto de relojes Undercut") y se lee la miniatura de la página (~600 px). Haciendo zoom (imagen más grande que la página, con `left`/`top` negativos) se obtiene cada toma a ~600 px.
5. Recortar con Python (PIL) y guardar en `undercut-web/img/`.

Revisar cada imagen: Canva a veces agrega texto de otras marcas (pasó con "FEROUCH" y con un parche de bandera japonesa; ambos se descartaron o corrigieron).

## 8. Pendientes (backlog)

**Marca y legal**
- [ ] Búsqueda formal de "Undercut" en INAPI, clases 14, 18, 25 y 35.
- [ ] Confirmar que la licencia del isotipo permite usarlo como marca, modificarlo y registrarlo.
- [ ] Decidir dirección del auto (hoy mira a la izquierda) y número (hoy "2"; propuesta "1" por la pole).

**Contenido**
- [ ] Actualizar `VISION_DE_NEGOCIO.md` al nombre Undercut, la bajada, los relojes y la paleta.
- [ ] Reemplazar textos de ejemplo de Ayuda, Tiendas y correo `contacto@undercut.cl` por políticas reales.
- [ ] Plan financiero con costos reales de proveedores.

**Fotos**
- [ ] Fotos con personas para billetera, colleras, corbata, weekender, lapicera, neceser y llavero (hoy son dibujos).
- [ ] Productos con isotipos antiguos: Polo Carbono, Camisa Oxford Celeste, Jockey Navy, Polera Taller.
- [ ] La hebilla del Cinturón Ejecutivo muestra un auto tipo sedán; retocar.
- [ ] Sesión de fotos real con prototipos antes del lanzamiento.

**Web**
- [ ] Separar `index.html` en HTML, CSS y JS, o migrar a un framework/plataforma de comercio (Shopify, VTEX, Jumpseller).
- [ ] Carro, pago, cuenta y club no guardan datos: conectar a una plataforma real.
- [ ] SEO: metadatos, Open Graph, sitemap; favicon con el isotipo compacto.
- [ ] Revisar accesibilidad y rendimiento (imágenes en WebP, tamaños responsive).
- [ ] Revisar la versión móvil página por página.

**Diagramas sugeridos para agregar**
- [ ] Mapa del recorrido de compra (descubrir → ficha → carro → pago → despacho).
- [ ] Modelo de datos de productos (producto, variante, talla, stock).
- [ ] Organigrama y cadena de abastecimiento (talleres de cuero, OEM de relojes, confección).

## 9. Cómo arrancar en Claude Code

```bash
git clone https://github.com/luisgodoyflores/proyecto-1-.git
cd proyecto-1-
git checkout claude/mens-clothing-store-vision-vyeayp   # o main si el PR #1 ya se fusionó
claude
```

Primeros pedidos sugeridos:
1. "Lee `docs/HANDOFF.md` y actualiza `VISION_DE_NEGOCIO.md` a la marca Undercut."
2. "Separa `undercut-web/index.html` en archivos y agrega un favicon con el isotipo compacto."
3. "Revisa la web en móvil y corrige lo que se vea mal."
