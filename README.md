# Taller Primo · web-del-primo

Web estática para el **taller de lampistería (fontanería) de un familiar**, el primo. Está hecha solo con HTML y CSS: sin frameworks, sin JavaScript y sin dependencias externas.

> ⚠️ **Contenido provisional.** Los datos de contacto, los precios y el horario son de ejemplo y no corresponden todavía a un negocio real. El formulario de contacto es una simulación y no envía ni guarda datos. Consulta [Estado del contenido y pendientes](#estado-del-contenido-y-pendientes).

---

## Contenido

- [Objetivo](#objetivo)
- [Qué incluye](#qué-incluye)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Cómo verla en local](#cómo-verla-en-local)
- [Decisiones técnicas](#decisiones-técnicas)
- [Accesibilidad](#accesibilidad)
- [Diseño: paleta y tipografía](#diseño-paleta-y-tipografía)
- [Ilustraciones](#ilustraciones)
- [Convenciones de código](#convenciones-de-código)
- [Estado del contenido y pendientes](#estado-del-contenido-y-pendientes)

---

## Objetivo

Dar presencia en Internet a un taller pequeño que hasta ahora depende del boca a boca. La web explica qué trabajos hace el taller, cómo se trabaja con él, cuánto cuesta orientativamente, cuándo abre y cómo contactar.

---

## Qué incluye

La web tiene dos páginas.

### `index.html` — página principal

Una página larga dividida en secciones, enlazadas desde el menú y el pie:

| Sección | Ancla | Qué muestra |
| --- | --- | --- |
| Portada | — | Título, lema, botones de acción e ilustración |
| Bloque promocional | — | Mensaje destacado o promoción del taller |
| Servicios | `#servicios` | Los trabajos del taller, agrupados por tipo (tres grupos de dos servicios) |
| Proceso | `#proceso` | Las cuatro etapas del servicio, en orden |
| Ejemplos | `#ejemplos` | Galería de tres ejemplos de trabajo con ilustración |
| Precios | `#precios` | Tabla de precios de referencia (solo mano de obra) |
| Horario | `#horario` | Tabla semanal con el estado abierto o cerrado de cada día |
| Sobre el taller | `#taller` | Cómo trabaja el taller y a quién atiende |
| Preguntas | `#preguntas` | Preguntas frecuentes en lista de definición |
| Contacto | `#contacto` | Teléfono, correo y dirección |
| Formulario | `#formulario` | Formulario de consulta (simulado) |

### `consejos.html` — consejos para el cliente

Página con cuatro consejos de mantenimiento, cada uno con su propia ancla. Incluye un enlace de vuelta a la página principal y enlaces cruzados a servicios, proceso y contacto.

---

## Estructura del proyecto

```text
web-del-primo/
├── index.html        # Página principal
├── consejos.html     # Página de consejos
├── style.css         # Hoja de estilos única para toda la web
├── README.md
└── img/
    ├── portada.svg   # Ilustración de la portada (provisional)
    ├── ciudad.svg    # Ilustración de ejemplo 1 (provisional)
    ├── montana.svg   # Ilustración de ejemplo 2 (provisional)
    └── carretera.svg # Ilustración de ejemplo 3 (provisional)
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
- Los elementos decorativos (el sello de la cabecera y los números de las etapas) se ocultan a los lectores de pantalla con `aria-hidden`.

---

## Diseño: paleta y tipografía

El azul de taller es el color principal, el amarillo se usa como acento y las líneas punteadas aparecen como detalle decorativo en títulos, cabecera y pie.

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

Las cuatro ilustraciones son archivos **SVG** originales (vectoriales, ligeros y escalables), creados para este proyecto con ayuda de IA ([Claude](https://www.anthropic.com/claude), de Anthropic). Todas usan `viewBox="0 0 400 260"` y los colores de la paleta de la web, y llevan `<title>` y `<desc>` para lectores de pantalla.

Son ilustraciones de muestra, **no trabajos reales** del taller, y así se indica bajo cada imagen de la galería. Ahora mismo son provisionales (ver el apartado siguiente).

---

## Convenciones de código

- **Nombres de clases en español**, en minúsculas y con guiones (`.portada-lema`, `.marca-sello`, `.tabla-contenedor`).
- Las clases de un mismo componente comparten prefijo: `.portada-*`, `.promo-*`, `.etapa-*`, `.pie-*`.
- Los estados y variantes se expresan con una segunda clase: `.boton-principal`, `.boton-secundario`, `.estado-abierto`, `.estado-cerrado`.
- El CSS está dividido en secciones numeradas y comentadas (paleta, base, títulos, enlaces, contenedor, cabecera, portada, botones, etc.), en el mismo orden en que aparecen los componentes en la página.

---

## Estado del contenido y pendientes

La **estructura, el diseño y el código** de la web ya están hechos y sirven para un taller de lampistería. Lo que falta es adaptar el **contenido**: los textos, las ilustraciones y varios nombres internos proceden de una plantilla con temática de taller de bicicletas y hay que sustituirlos.

### Contenido por adaptar

- [ ] Reescribir los textos de servicios, proceso, preguntas frecuentes, «Sobre el taller», bloque promocional y tabla de precios con los trabajos reales de lampistería.
- [ ] Reescribir `consejos.html`: ahora trata sobre cuidado de bicicletas, y sus anclas (`#neumaticos`, `#cadena`, `#frenos`, `#guardado`) hay que renombrarlas.
- [ ] Sustituir las cuatro ilustraciones por otras de lampistería (o por fotos reales), con sus textos `alt`, `<title>`, `<desc>` y créditos, y renombrar los archivos (`ciudad.svg`, `montana.svg`, `carretera.svg`).
- [ ] Cambiar las opciones del desplegable «Tipo de servicio» del formulario (`pinchazo`, `frenos`, `cambios`…).
- [ ] Actualizar el `<title>` y la `meta description` de ambas páginas, que mencionan bicicletas.
- [ ] Limpiar los comentarios de `style.css` con referencias a bicis («cinta de manillar», «como una cadena»).

### Nombre y marca

- [ ] Unificar el nombre en **Taller Primo**. Quedan restos de «Piñón Fijo» en el pie de `index.html`, en la sección «Sobre el taller», en el comentario inicial de `style.css` y en el correo de ejemplo (`hola@pinonfijo.example`).
- [ ] Cambiar las iniciales «PF» del sello de la cabecera por las del nombre definitivo.

### Datos reales

- [ ] Sustituir teléfono, correo, dirección, horario y precios de ejemplo por los reales del taller.
- [ ] Retirar los avisos de «datos ficticios» y de «simulación» cuando ya no apliquen.

### Mejoras posibles

- [ ] Añadir enlaces a `#ejemplos` y `#taller` en el menú, ya que ahora solo se llega bajando por la página.
- [ ] Sustituir el formulario simulado por uno funcional (servicio de formularios o backend).
- [ ] Añadir un mapa e indicaciones para llegar, como anuncia la sección de contacto.
- [ ] Añadir `favicon`, metadatos para redes sociales (Open Graph) y un archivo `LICENSE`.

---

## Licencia

Sin licencia definida por ahora. Si piensas compartir el proyecto públicamente, conviene añadir un archivo `LICENSE`.
