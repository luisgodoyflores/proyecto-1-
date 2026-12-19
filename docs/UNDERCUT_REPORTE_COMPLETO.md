# Undercut — Reporte completo del proyecto

> Marca chilena de ropa, accesorios y relojes inspirada en el automovilismo.
> **Avanza con la ayuda de tu box.**
> Documento único para traspasar el proyecto a Claude Code. Diciembre 2026.

## Índice
1. Instrucciones para Claude Code
2. Informe de traspaso (contexto, decisiones, marca, web, productos, imágenes, pendientes)
3. Anexo: Visión de negocio original

---

## Parte 1 · Instrucciones para Claude Code


Marca chilena de ropa, accesorios y relojes para hombre inspirada en el automovilismo.
**Bajada:** "Avanza con la ayuda de tu box". El dueño es CEO de una empresa de innovación (sustentabilidad y seguridad en minería); escribe en español de Chile. Responde y escribe todo el contenido en español.

Lee `docs/HANDOFF.md` antes de cambiar algo: tiene el contexto completo, las decisiones tomadas, los diagramas y el backlog.

### Estructura
- `VISION_DE_NEGOCIO.md` — visión de negocio (escrita para la marca de trabajo "TORQUE"/"Pit Lane"; el nombre final es **Undercut**).
- `undercut-web/index.html` — tienda web completa en un solo archivo (HTML + CSS + JS sin dependencias). Fotos en `undercut-web/img/` (`img/p/` personas con ropa, `img/a/` personas con relojes y accesorios).
- `marca/undercut-identidad.html` — manual de marca. `marca/undercut-isotipo-{negro,marfil,rojo,burdeos}.svg` — isotipo vectorial.
- `marca/undercut-relojes.html` — diseño de los 3 relojes.
- `marca/pit-lane-*.html`, `marca/chasis-logo.html` — propuestas descartadas; solo historial, no editar.

### Cómo ver la web
Abre `undercut-web/index.html` en un navegador. La navegación usa anclas (`#inicio`, `#relojes`, `#pole-chrono`, `#ropa`, `#accesorios`, `#nuevo`, `#sale`, `#ayuda`, `#box-spirit`, `#tiendas`). No hay build ni servidor.

### Reglas de marca (no romper)
- Colores: Rosso Box `#CC0A14`, Carbono `#0F0F0F`, Plata `#C7CACC`, Marfil `#F6F4EF`; acento Giallo Pole `#FFF200` (máx. 10% de una pieza).
- Tipografías: Exo 2 Black Italic (títulos de marca), IBM Plex Sans (textos), IBM Plex Mono (datos y bajada).
- Isotipo: monoplaza de Gran Premio de los años 50 (ilustración con licencia comprada por el dueño, vectorizada). En la web es la función `car()` (versión completa) y `carS()`/`badgeUC()` (versión compacta para tamaños pequeños).
- En la ropa el isotipo va **pequeño en el pecho** (4–5 cm), como el avión de Ferouch.
- Nunca usar nombres, logos ni formas distintivas de Ferrari, Rolex, TAG Heuer, Ferouch u otras marcas. Nada de escudo amarillo con caballo ni fondo amarillo con insignia roja y negra.
- No inventar textos de otras marcas en imágenes generadas; revisar cada foto antes de usarla.

### Convenciones del código web
- Datos en JS: `WATCHES` (3 relojes con variantes y `photos`), `PRODUCTS` (ropa y accesorios; `img` = foto en `img/`, `art` = dibujo SVG de respaldo), `ART` (dibujos SVG de prendas).
- Cada color va como token CSS en `:root`; mantener modo oscuro.
- Al agregar una foto nueva: guardarla en `undercut-web/img/` (subcarpeta según tipo) y referenciarla con ruta relativa.
- Precios en CLP con `toLocaleString('es-CL')`; 6 cuotas sin interés; despacho gratis sobre $59.990.

### Git
- Trabajo en ramas `claude/...`; PR abierto: https://github.com/luisgodoyflores/proyecto-1-/pull/1
- Mensajes de commit en español.

---

## Parte 2 · Informe de traspaso


Informe para continuar el proyecto en Claude Code: qué existe, qué se decidió y por qué, y qué falta.
Fecha: diciembre 2026.

---

### 1. Resumen

**Undercut** es una marca chilena de ropa, accesorios y relojes para hombre inspirada en el automovilismo, con la tienda Ferouch (Chile, marca de aviación "Flying Spirit") como referencia de modelo de negocio.

- **Nombre:** Undercut, la jugada de entrar primero a boxes para salir adelante.
- **Bajada:** "Avanza con la ayuda de tu box".
- **Cliente:** hombre de 28 a 55 años, ABC1/C2, profesional, aficionado a los autos.
- **Productos:** ropa (polos, camisas, poleras, polerones, chaquetas, jockeys), accesorios (cinturones, billeteras, colleras, corbatas, bolsos, lapicera, llavero) y una línea de 3 relojes.

### 2. Inventario de entregables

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

### 3. Historial de decisiones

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

### 4. Identidad de marca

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

### 5. Arquitectura de la tienda web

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

### 6. Productos

**Relojes:**

| Ref | Nombre | Tipo | Precio objetivo |
|---|---|---|---|
| UC-01 | Pole Chrono | Cronógrafo 40 mm, bisel taquimétrico, esfera panda | $1.290.000 |
| UC-02 | Paddock GT | Brazalete integrado 39 mm, esfera textura de neumático | $890.000 |
| UC-03 | Box Square | Cronógrafo cuadrado 39 mm, franja de carrera | $1.090.000 |

Tomados como tipologías (no copias) del Daytona, Land-Dweller y Monaco. Precios y especificaciones son objetivos de diseño, sin cotizar.

**Ropa y accesorios:** ver `PRODUCTS` en `index.html`. Precios entre $19.990 y $219.990 (referenciales).

### 7. Cómo se generaron las imágenes (Canva)

Las fotos son **generadas con Canva**, no fotografía real. Flujo usado:
1. Dibujar la prenda o el reloj en SVG y exportarlo a PNG (Playwright).
2. Subirlo a Canva (`create-upload-url` + POST de los bytes).
3. `generate-image` con el PNG como `imageReferences`.
4. Canva solo entrega miniaturas de 200 px; para más resolución se inserta la imagen en una página de un diseño de Canva (diseño "Fotos de producto de relojes Undercut") y se lee la miniatura de la página (~600 px). Haciendo zoom (imagen más grande que la página, con `left`/`top` negativos) se obtiene cada toma a ~600 px.
5. Recortar con Python (PIL) y guardar en `undercut-web/img/`.

Revisar cada imagen: Canva a veces agrega texto de otras marcas (pasó con "FEROUCH" y con un parche de bandera japonesa; ambos se descartaron o corrigieron).

### 8. Pendientes (backlog)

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

### 9. Cómo arrancar en Claude Code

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

---

## Parte 3 · Anexo: Visión de negocio original

> Escrita con el nombre de trabajo TORQUE. El nombre final es **Undercut**; actualizar este documento es una tarea pendiente.


> Documento de trabajo · Noviembre 2026
> Marca elegida: **PIT LANE** (ver `marca/pit-lane-lookbook.html`)

---

### 1. La idea en una frase

**Ropa y accesorios para el hombre que vive la vida como se maneja un buen auto: con precisión, carácter y estilo propio.**

Así como Ferouch construyó su identidad sobre el **volar y la aviación** (libertad, aventura, horizonte), esta marca se construye sobre el **universo del automóvil**: la ingeniería, la velocidad controlada, el diseño clásico, los circuitos, el taller y la ruta. No es una tienda "para fanáticos de autos" con estampados de logos; es una **marca de estilo masculino** cuyo ADN, materiales y relato vienen del mundo motor.

---

### 2. Aprendizajes del referente (Ferouch → Aviación)

| Lo que hace bien el modelo de referencia | Cómo lo traducimos al mundo automotriz |
|---|---|
| Un **concepto emocional** claro (volar = libertad) | **Conducir = control, carácter y camino propio** |
| Producto con **detalles temáticos sutiles**, no disfraz | Costuras tipo volante de cuero, forros con trazado de circuitos, botones tipo perilla de tablero |
| **Relato de marca** coherente en tienda, packaging y redes | "Garage" como concepto de tienda, cajas tipo caja de herramientas, piezas numeradas como chasis |
| Línea de accesorios que **completa el look** y sube el ticket | Relojes, cinturones, colleras, bolsos, corbatas y billeteras con lenguaje automotriz |
| Público aspiracional pero accesible | Hombre 28–55 años, profesional, que valora calidad y diseño |

**Diferenciación clave:** la aviación evoca el cielo y lo lejano; el auto es **cercano, tangible y cotidiano** — casi todos nuestros clientes manejan. Eso nos permite una conexión más diaria y una comunidad física (rutas, encuentros, track days).

---

### 3. Misión, Visión y Valores

**Misión**
Diseñar ropa y accesorios masculinos de alta calidad que transmitan la precisión, la pasión y la elegancia del mundo automotriz, para que cada cliente se vista con el mismo cuidado con que se diseña un gran auto.

**Visión (5 años)**
Ser la marca de referencia en Latinoamérica de estilo masculino inspirado en el motor, reconocida por su diseño, su calidad y por una comunidad activa de clientes que comparten la cultura de la ruta.

**Valores**
1. **Precisión** — Terminaciones impecables; cada costura cuenta, como cada tornillo.
2. **Carácter** — Diseño con personalidad, nunca genérico.
3. **Herencia** — Respeto por lo clásico (autos de época, artesanía del cuero).
4. **Movimiento** — Prendas cómodas para un hombre que no se detiene.
5. **Responsabilidad** — Materiales trazables, cuero curtido responsablemente y reutilización de materiales automotrices (upcycling).

---

### 4. Identidad de marca

**Nombres posibles** (validar disponibilidad de marca y dominio):
- **TORQUE** — fuerza que hace girar; corto, internacional.
- **Pit Lane** — la zona de los equipos en el circuito.
- **Garage 1960** — herencia, taller, época dorada.
- **Ruta & Cuero** — más local, artesanal.
- **Chasis** — la estructura que sostiene todo.

**Tagline sugeridos**
- "Vestido para la ruta."
- "Ingeniería de estilo."
- "Hecho para avanzar."

**Lenguaje visual**
- Paleta: negro carbón, gris grafito, cuero coñac, verde británico de carreras (*British Racing Green*), acento rojo o naranja de tablero.
- Texturas: fibra de carbono, cuero perforado de volante, aluminio cepillado, rejilla de radiador.
- Tipografía: geométrica tipo instrumental de tablero + una serif clásica para el relato de herencia.
- Iconografía propia (evitar logos de marcas de autos — riesgo legal): siluetas genéricas, banderas a cuadros, velocímetros, curvas de circuito.

---

### 5. Portafolio de productos

#### 5.1 Ropa (≈ 55% de las ventas)
| Línea | Concepto | Ejemplos |
|---|---|---|
| **Gran Turismo** (formal) | El viaje largo con elegancia | Camisas con puños para colleras, blazers con forro estampado de circuitos, pantalones de vestir |
| **Paddock** (smart casual) | Fin de semana en el circuito | Polos piqué, chaquetas tipo *racing jacket* en cuero o nylon, chinos |
| **Taller** (casual/urbano) | Lo auténtico, las manos en el motor | Overshirts de mezclilla tipo mecánico, poleras premium, chaquetas *work wear* |

#### 5.2 Accesorios (≈ 45% de las ventas — mayor margen)
| Producto | Diseño con ADN automotriz | Rango de precio sugerido (CLP) |
|---|---|---|
| **Relojes** | Esferas tipo tacómetro, cronógrafos, correas de cuero perforado tipo guante de piloto | $120.000 – $450.000 |
| **Cinturones** | Cuero de alta calidad, hebillas inspiradas en cinturón de seguridad o parrilla de radiador | $35.000 – $90.000 |
| **Colleras** | Llantas, pistones, volantes, banderas a cuadros, bujías; en acero, plata y esmalte | $25.000 – $80.000 |
| **Bolsos** | Weekender tipo maleta de auto clásico, mochila de cuero, porta-documentos con costura de volante | $90.000 – $280.000 |
| **Corbatas** | Seda con patrones sutiles: trazados de circuitos, rejillas, motivos de época | $25.000 – $55.000 |
| **Billeteras** | Cuero perforado, costura de diamante (tipo asiento clásico), tarjetero con detalle de fibra de carbono, RFID | $30.000 – $85.000 |

#### 5.3 Líneas especiales
- **Ediciones Numeradas** — series limitadas (ej. 200 unidades) numeradas "como un chasis".
- **Línea Upcycling** — cinturones y billeteras hechos con cinturones de seguridad y cuero de tapicería recuperados: conecta con sustentabilidad y genera una gran historia.
- **Cajas de regalo "Kit de Piloto"** — reloj + colleras + billetera; clave para Día del Padre, Navidad y regalos corporativos.

---

### 6. Cliente objetivo

**Segmento principal — "El Piloto Urbano"**
- Hombre de 28 a 55 años, nivel socioeconómico medio-alto (ABC1/C2).
- Profesional, ejecutivo o emprendedor; maneja a diario y le gustan los autos (no necesariamente un experto).
- Valora calidad, diseño y que lo que viste "cuente una historia".

**Segmentos secundarios**
- **Quien regala** (parejas, hijos, empresas): compra accesorios y cajas de regalo.
- **El Coleccionista**: entusiasta de autos clásicos y de carreras, compra ediciones limitadas.
- **Corporativo**: concesionarios, clubes de autos, marcas automotrices y empresas que buscan regalos para clientes o ejecutivos.

---

### 7. Propuesta de valor

1. **Estilo con identidad**: la única tienda que integra moda masculina completa + accesorios bajo un concepto automotriz coherente.
2. **Sutileza, no disfraz**: los guiños al mundo motor se descubren en los detalles; se puede usar en la oficina.
3. **Calidad de ingeniería**: cuero genuino, materiales premium, garantía extendida en relojes y marroquinería.
4. **Experiencia**: tienda tipo "garage", personalización (grabado láser de iniciales en billeteras, cinturones y relojes) y eventos con la comunidad.
5. **Propósito**: línea upcycling y trazabilidad de materiales.

---

### 8. Experiencia de cliente y canales

**Tienda física "El Garage"**
- Diseño interior de taller premium: herramientas vintage, piso tipo pista, iluminación de boxes.
- Un **auto clásico exhibido** (rotativo, en alianza con coleccionistas o clubes).
- **Barra de personalización**: grabado láser y armado de cajas de regalo.
- Ubicación inicial sugerida: zona de alto tránsito ABC1 (ej. Las Condes / Vitacura) o un *pop-up* en mall premium.

**Canal digital (desde el día 1)**
- E-commerce propio (Shopify o similar) con "arma tu kit".
- Instagram y TikTok: contenido de rutas, autos clásicos, detrás de escena del diseño.
- Marketplaces premium como canal complementario.

**Comunidad "Club de Ruta"**
- Programa de fidelización con niveles: *Novato → Piloto → Campeón*.
- Salidas de ruta mensuales, track days, encuentros de autos clásicos con lanzamientos de colección.
- Alianzas con concesionarios premium, clubes de autos, autódromos y talleres de restauración.

---

### 9. Modelo de negocio (referencial — validar con datos de mercado)

**Fuentes de ingreso**
1. Venta retail física.
2. E-commerce.
3. Venta corporativa (regalos para concesionarios y empresas).
4. Ediciones limitadas y colaboraciones.

**Supuestos de márgenes**
- Ropa: margen bruto 50–60%.
- Accesorios: margen bruto 60–70% (palanca principal de rentabilidad).
- Meta de ticket promedio: $85.000 – $120.000 CLP (ropa + al menos un accesorio).

**Abastecimiento**
- Marroquinería con talleres de cuero nacionales (calidad + relato local).
- Relojes: marca blanca con diseño propio (fabricante OEM) en primera etapa.
- Ropa: confección local para líneas premium; importación para básicos.

**Inversión inicial estimada (orden de magnitud):** tienda pop-up + e-commerce + primera colección → validar en el plan financiero detallado.

---

### 10. Hoja de ruta

| Fase | Plazo | Hitos |
|---|---|---|
| **1. Arranque (Boxes)** | Meses 0–6 | Registro de marca, diseño de identidad, primera colección de accesorios (billeteras, cinturones, colleras, corbatas), e-commerce, redes sociales |
| **2. Primera Vuelta** | Meses 6–12 | Pop-up físico, línea de ropa Paddock y Gran Turismo, primeros eventos de comunidad, venta corporativa |
| **3. Aceleración** | Año 2 | Tienda "El Garage" propia, línea de relojes, línea upcycling, programa Club de Ruta |
| **4. Gran Premio** | Años 3–5 | Segunda tienda, expansión a Perú/Colombia/México vía e-commerce y distribuidores, colaboraciones con autódromos o marcas de autos (con licencia) |

---

### 11. Indicadores clave (KPIs)

- Ventas mensuales y crecimiento mes a mes.
- Ticket promedio y % de compras que incluyen accesorio.
- Tasa de recompra a 6 meses (meta: >30%).
- Conversión e-commerce (meta: 1,5–2,5%).
- Miembros activos en el Club de Ruta.
- % de ventas de la línea upcycling / materiales trazables.

---

### 12. Riesgos y mitigación

| Riesgo | Mitigación |
|---|---|
| Uso de logos/marcas de autos sin licencia | Diseño propio y genérico; licencias solo vía acuerdos formales |
| Concepto percibido como "de nicho" | Comunicar estilo primero, auto en segundo plano; diseño usable en la oficina |
| Dependencia de proveedores de relojes | Partir con OEM confiable y ampliar gradualmente |
| Estacionalidad (Día del Padre, Navidad) | Venta corporativa y ediciones limitadas a lo largo del año |
| Competencia de grandes tiendas | Diferenciar por experiencia, comunidad y personalización |

---

### 13. Próximos pasos recomendados

1. **Validar el concepto**: 15–20 entrevistas con clientes objetivo y un sondeo en clubes de autos.
2. **Elegir nombre** y registrar marca (INAPI) y dominio.
3. **Prototipar 10 productos estrella** (3 billeteras, 2 cinturones, 3 colleras, 2 corbatas).
4. **Prueba de mercado**: preventa online + stand en un evento automotriz.
5. **Plan financiero** detallado con costos reales de proveedores.

---

*La visión resumida:* **"No vendemos ropa con autos. Vendemos el estilo de quien entiende que el camino importa tanto como el destino."**
