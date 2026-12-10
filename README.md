# Taller Primo · web-del-primo

Web estática de un taller ficticio de **reparación y mantenimiento de bicicletas**. Es un proyecto de práctica de HTML y CSS: sin frameworks, sin JavaScript y sin dependencias externas.

> ⚠️ **Todo el contenido es ficticio.** Los precios, el horario, el teléfono, el correo y la dirección están inventados y no corresponden a ningún negocio ni persona real. El formulario de contacto es una simulación y no envía ni guarda datos.

---

## Contenido

- [Qué incluye](#qué-incluye)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Cómo verla en local](#cómo-verla-en-local)
- [Decisiones técnicas](#decisiones-técnicas)
- [Accesibilidad](#accesibilidad)
- [Diseño: paleta y tipografía](#diseño-paleta-y-tipografía)
- [Ilustraciones](#ilustraciones)
- [Convenciones de código](#convenciones-de-código)
- [Pendiente y posibles mejoras](#pendiente-y-posibles-mejoras)

---

## Qué incluye

La web tiene dos páginas.

### `index.html` — página principal

Una página larga dividida en secciones, enlazadas desde el menú y el pie:

| Sección | Ancla | Qué muestra |
| --- | --- | --- |
| Portada | — | Título, lema, botones de acción e ilustración del taller |
| Bloque promocional | — | Aviso para revisar la bici antes de volver a usarla |
| Servicios | `#servicios` | Seis trabajos agrupados en ruedas y neumáticos, frenos y transmisión, y revisiones generales |
| Proceso | `#proceso` | Las cuatro etapas del servicio: revisión, presupuesto, reparación y recogida |
| Ejemplos | `#ejemplos` | Galería con bicicletas de ciudad, de montaña y de carretera |
| Precios | `#precios` | Tabla de precios de referencia (solo mano de obra) |
| Horario | `#horario` | Tabla semanal con el estado abierto o cerrado de cada día |
| Sobre el taller | `#taller` | Cómo trabaja el taller y a quién atiende |
| Preguntas | `#preguntas` | Preguntas frecuentes en lista de definición |
| Contacto | `#contacto` | Datos de contacto ficticios |
| Formulario | `#formulario` | Formulario de consulta (simulado) |

### `consejos.html` — consejos de mantenimiento

Cuatro hábitos para cuidar la bicicleta, cada uno con su propia ancla:

- `#neumaticos`: revisar la presión.
- `#cadena`: mantenerla limpia y con poco aceite.
- `#frenos`: probarlos antes de salir.
- `#guardado`: guardarla en un sitio seco.

Incluye un enlace de vuelta a la página principal y enlaces cruzados a servicios, proceso y contacto.

---

## Estructura del proyecto

```text
web-del-primo/
├── index.html        # Página principal
├── consejos.html     # Página de consejos
├── style.css         # Hoja de estilos única para toda la web
├── README.md
└── img/
    ├── portada.svg   # Ilustración de la portada (bici en un soporte de taller)
    ├── ciudad.svg    # Bicicleta de ciudad
    ├── montana.svg   # Bicicleta de montaña
    └── carretera.svg # Bicicleta de carretera
```

Las páginas HTML cargan las imágenes desde la carpeta `img/` (por ejemplo, `img/portada.svg`), así que esa carpeta debe existir con ese nombre y en esa ubicación.

---

## Cómo verla en local

No necesita instalación ni compilación.

**Opción 1: abrir el archivo.** Haz doble clic en `index.html` o arrástralo al navegador.

**Opción 2: servidor local** (útil para comprobar rutas como en un hosting real). Desde la carpeta del proyecto:

```bash
python3 -m http.server 8000
```

Después abre <http://localhost:8000> en el navegador.

Al ser un sitio estático, se puede publicar tal cual en cualquier alojamiento de archivos estáticos, como GitHub Pages, Netlify o similares.

---

## Decisiones técnicas

- **Solo HTML5 y CSS3.** No hay JavaScript ni librerías externas. Tampoco se cargan fuentes, iconos ni imágenes desde otros dominios.
- **Sin media queries.** La adaptación a móvil, tableta y escritorio se resuelve con:
  - **Flexbox con `flex-wrap`** en la cabecera, el menú, la portada, el bloque promocional, las etapas del proceso y el pie.
  - **CSS Grid con `repeat(auto-fit, minmax(14rem, 1fr))`** en los grupos de contenido y en la galería.
  - **Tablas dentro de un contenedor con `overflow-x: auto`**, para que se desplacen en horizontal en pantallas estrechas sin romper la página.
- **Variables CSS** (`:root`) para colores y tipografías, de modo que cambiar la identidad visual sea cuestión de editar unas pocas líneas.
- **Unidades relativas** (`rem`) para tamaños y espaciados.
- **Fuentes del sistema**: Franklin Gothic Medium (con Arial Narrow, Arial y sans-serif como alternativas) para títulos, y Verdana (con Geneva y sans-serif) para el texto.
- **Botón «volver arriba»** fijo en la esquina inferior derecha, hecho solo con CSS y un enlace a `#arriba`. El contenedor general reserva un margen derecho para que el botón nunca tape contenido.
- **Formulario de simulación.** Usa validación nativa de HTML (`required`, `minlength`, `maxlength`, `type="email"`) y no envía datos a ningún servidor.

---

## Accesibilidad

La web se ha construido pensando en la accesibilidad desde el HTML:

- Estructura semántica: `header`, `nav`, `main`, `section`, `article`, `aside`, `figure` y `footer`.
- Un único `h1` por página y jerarquía de títulos ordenada.
- Idioma declarado (`lang="es"`) y navegaciones etiquetadas con `aria-label`.
- Cada sección enlazada con su título mediante `aria-labelledby`.
- La página actual se marca en el menú con `aria-current="page"`.
- Todas las imágenes tienen texto alternativo descriptivo, y los SVG incluyen además `<title>` y `<desc>` internos.
- Las tablas llevan `<caption>` y celdas de encabezado con `scope`.
- Los contenedores de tablas con desplazamiento son accesibles con teclado (`tabindex="0"`, `role="region"`).
- Cada campo del formulario tiene su `<label>` asociado, y el aviso de simulación se vincula al formulario con `aria-describedby`.
- Foco de teclado visible en enlaces, botones y campos, con un contorno de color adaptado a cada fondo.
- El estado abierto o cerrado del horario se indica con texto, no solo con color.
- Los elementos decorativos (sello «PF», números de las etapas) se ocultan a los lectores de pantalla con `aria-hidden`.

---

## Diseño: paleta y tipografía

La identidad visual evoca un taller de bicis: azul de taller, amarillo de cinta de manillar y líneas punteadas que recuerdan una cadena.

| Variable | Color | Uso |
| --- | --- | --- |
| `--azul` | `#14394F` | Cabecera, pie, títulos y botones |
| `--azul-oscuro` | `#0E2A3B` | Estado «hover» y fondos muy oscuros |
| `--azul-claro` | `#E3ECF0` | Secciones alternas |
| `--amarillo` | `#F4B400` | Acento, bloque promocional y sello |
| `--rojo` | `#B3261E` | Avisos y estado «cerrado» |
| `--verde` | `#14532D` | Estado «abierto» |
| `--enlace` | `#0A5A8C` | Enlaces sobre fondo claro |
| `--texto` | `#1E2A32` | Texto principal |
| `--texto-suave` | `#43545E` | Créditos y notas |
| `--fondo` | `#F4F7F6` | Fondo general de la página |

---

## Ilustraciones

Las cuatro ilustraciones son archivos **SVG** originales (vectoriales, ligeros y escalables), creados para este proyecto con ayuda de IA ([Claude](https://www.anthropic.com/claude), de Anthropic). Todas usan viewBox `0 0 400 260` y los colores de la paleta de la web.

Las bicicletas de ciudad, montaña y carretera son ilustraciones de muestra, **no trabajos reales** del taller. Así se indica en la propia web mediante un crédito bajo cada imagen.

---

## Convenciones de código

- **Nombres de clases en español**, en minúsculas y con guiones (`.portada-lema`, `.marca-sello`, `.tabla-contenedor`).
- Las clases de un mismo componente comparten prefijo: `.portada-*`, `.promo-*`, `.etapa-*`, `.pie-*`.
- Los estados y variantes se expresan con una segunda clase: `.boton-principal`, `.boton-secundario`, `.estado-abierto`, `.estado-cerrado`.
- El CSS está dividido en secciones numeradas y comentadas (paleta, base, títulos, enlaces, contenedor, cabecera, portada, botones, etc.), en el mismo orden en que aparecen los componentes en la página.

---

## Pendiente y posibles mejoras

- [ ] **Unificar el nombre del taller.** Hoy conviven «Taller Primo» (títulos, cabecera, `consejos.html`) y «Taller Piñón Fijo» (pie de `index.html`, sección «Sobre el taller», comentario de `style.css` y correo de ejemplo). El sello «PF» corresponde a «Piñón Fijo».
- [ ] Añadir un enlace a `#ejemplos` y `#taller` en el menú, ya que ahora solo se llega a esas secciones bajando por la página.
- [ ] Sustituir los datos ficticios (contacto, horario y precios) cuando el negocio sea real.
- [ ] Sustituir el formulario simulado por uno funcional (servicio de formularios o backend).
- [ ] Añadir un mapa y las indicaciones para llegar, como anuncia la sección de contacto.
- [ ] Más páginas de consejos o un pequeño blog de mantenimiento.
- [ ] Añadir `favicon`, metadatos para redes sociales (Open Graph) y un archivo `LICENSE`.

---

## Licencia

Sin licencia definida por ahora. Si piensas compartir el proyecto públicamente, conviene añadir un archivo `LICENSE`.
