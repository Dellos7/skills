---
name: crear-presentacion-visual
description: >-
  Crea o amplía presentaciones web HTML interactivas y visuales para las
  asignaturas de informatica-eso-bat siguiendo exactamente el estilo, paleta,
  controles de navegación/PDF y diseño pedagógico de presentacion-hardware.
  Úsala siempre que el usuario pida una presentación, diapositivas o material
  visual para explicar un tema o bloque de contenidos en clase.
---

# Crear presentación visual de aula

Esta skill estandariza el diseño, la estructura y la calidad pedagógica de las presentaciones interactivas del repositorio `informatica-eso-bat` (estilo `presentacion-hardware`).

## 1. Dónde crear los archivos y cómo mantenerlos genéricos

- Crea una carpeta `presentacion-<tema>/` dentro del directorio del tema correspondiente para presentaciones exclusivas de una asignatura.
- **Presentaciones reutilizables entre varias asignaturas:** ubícalas en `informatica-eso-bat/presentaciones/<tema>/` (con un índice general en `presentaciones/index.md`) y configura el botón `🏠 Volver` (`id="btn-back"`) de forma inteligente: respetar un parámetro `?volver=` relativo seguro si viene indicado, si no usar `history.back()` cuando `document.referrer` pertenezca al mismo `location.origin` y no sea la propia presentación, y mantener `href="../"` como respaldo.
- Archivo principal: `presentacion-<tema>/index.html`.
  - **OBLIGATORIO:** debe empezar directamente por `<!DOCTYPE html>`. **Nunca** añadas *frontmatter* YAML de Jekyll (`---`), porque rompería la vista de presentación a pantalla completa.
- Recursos visuales fotográficos o ilustraciones: `presentacion-<tema>/img/*.jpg` (rutas relativas `./img/...`).
- **Presentaciones autocontenidas y reutilizables:**
  - **No** incluyas enlaces a apuntes (`apuntes-*.md`) ni referencias o enlaces a actividades concretas (`Actividad 1`, `../actividad*/`, entregas, rúbricas o herramientas específicas de una tarea) dentro de la presentación, salvo que el usuario lo pida expresamente.
  - Evita también atar el título, el `kicker` o el pie de diapositiva a una asignatura, curso o número de tema concreto para poder reutilizarla fácilmente en otros grupos o niveles.
  - En la barra inferior conserva únicamente el enlace genérico `🏠 Volver` (`../`). El enlace *desde* el `index.md` del tema *hacia* la presentación se puede añadir externamente si procede.

## 2. Plantilla base obligatoria

Parte siempre de [plantilla-base.html](./references/plantilla-base.html) y respeta su sistema de diseño:

- **Paleta CSS (`:root`):** fondo exterior `--bg: #eef2f6`, tarjeta blanca `--slide-bg: #ffffff`, texto `--ink: #0f172a` / `--muted: #475569`, acento teal `--accent: #157878` / `--accent-dark: #0e5a5a` / `--accent-soft: #e6f4f3`, avisos semánticos (`--warn-*`, `--ok-*`, `--err-*`).
- **Portada (`.slide.cover`):** degradado `linear-gradient(135deg, #0f2d38 0%, #157878 65%, #1d9a8c 100%)`, `.kicker`, `h1`, `.subtitle` y `.cover-tags`.
- **Contenedor fijo de diapositiva:** `max-width: 1240px; max-height: 720px; overflow: hidden;` con animación `fadeIn` limpia.
- **Barra inferior `.controls`:** fondo `#0f172a`, barra de progreso `#2dd4bf`, botón `🏠 Volver` (`../`), botón `🗂️ Índice` (tecla `G`), `◀ Anterior` / `contador` / `Siguiente ▶`, `🖨️ PDF` (`window.print()`), pantalla completa `⛶` (tecla `F`) y soporte táctil + atajos `← → Espacio PageUp PageDown Home End Esc`.
- **Impresión / PDF (`@media print`):** paisaje (`landscape`), una diapositiva por página sin barra inferior ni modal.

## 3. Principios pedagógicos y densidad visual

El objetivo es sustituir muros de texto por apoyo visual claro para proyectar en clase y estudiar:

1. **Una idea principal por diapositiva.** Entre **10 y 15 diapositivas** por tema.
2. **Progresión didáctica habitual:**
   - Portada → Visión global → Anatomía/conceptos con imágenes o esquemas → Comparativas y tablas → Buenas prácticas / errores habituales → Cierre con resumen de ideas clave, buenas prácticas o diagnóstico (genérico y reutilizable en cualquier curso).
3. **Cero muros de texto:** máximo 4–6 viñetas cortas (`.points`) por columna (o hasta 8 ítems compactos en una leyenda numerada `.parts-list`).
4. **Cero recortes verticales:** todo el contenido debe caber cómodamente dentro de `max-height: 720px` sin necesidad de *scroll* en escritorio/proyector. Si una diapositiva se aprieta, **divídela en dos** o sintetiza el texto; nunca reduzcas la tipografía hasta hacerla ilegible.

## 4. Catálogo de recursos visuales

Elige el recurso adecuado para cada diapositiva y **no repitas la misma foto en dos diapositivas seguidas**:

- **Fotografías de estudio (`img/*.jpg`, 16:9):** úsalas para hardware real, dispositivos o escenas físicas. Si las generas con `image-generator`, pide fondo neutro/oscuro limpio, iluminación de estudio y **estrictamente sin texto, etiquetas, números ni marcas de agua** dentro de la imagen.
- **Fotos anotadas con pines interactivos (`.annotated-wrap` + `.pin` + `.parts-list`):** ideales para explicar qué hace cada parte de un objeto real sin ensuciar la imagen. Usa `img { height: auto; }` (nunca `object-fit: cover`) para que los porcentajes `left`/`top` de cada pin coincidan en cualquier pantalla y al imprimir a PDF.
- **SVG inline (`<svg viewBox="...">`):** obligatorio para diagramas con texto, números, topologías de red, proporciones a escala, flujos o comparativas. Queda nítido a cualquier zoom en proyector y PDF.
- **Micro-widgets interactivos (opcional):** solo cuando aporten claridad en vivo (p. ej. calculadora de 8 bits). Deben mostrar un **ejemplo completo resuelto por defecto** (para que el PDF salga útil) y llamar a `btn.blur()` tras cada clic para que la barra espaciadora siga avanzando de diapositiva.
- **Componentes CSS reutilizables:** `.grid-2`, `.grid-3`, `.points`, `.callout` (base, `.warn`, `.ok`, `.err`), `.card` / `.card.featured`, `table.clean`, `.pill-row` / `.pill`, `.slide-foot`.

## 5. Checklist de verificación antes de entregar

1. `index.html` empieza directamente por `<!DOCTYPE html>` (sin *frontmatter* YAML).
2. Todas las rutas `./img/...` existen en disco y el botón `🏠 Volver` (`../`) apunta correctamente.
3. No hay enlaces a apuntes ni referencias a actividades concretas, entregas o cursos específicos dentro de las diapositivas (salvo petición expresa).
4. El contador inicial del footer (ej. `1 / 12`) coincide con el número total de `<section class="slide">`.
5. El bloque `<script>` no tiene errores de sintaxis.
6. **Revisión visual:** comprueba en navegador (escritorio/proyector ~1280×720 o mayor) que ninguna diapositiva recorta contenido (`scrollHeight <= clientHeight`), que los pines (si hay) apuntan al componente exacto y que los widgets interactivos responden bien.
