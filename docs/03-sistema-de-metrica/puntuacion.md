# Modelo de puntuación de UI (0–10)

> Apartado 03 (sistema de métrica) del auditor de UI.
>
> **Versión del modelo:** `0.1` (borrador) · 24/10/2026
> **Estado:** completo pero **provisional**. Los pesos y umbrales sin fuente en los apartados 01 y 02 son propuesta del proyecto (`origen: proyecto`) y están reunidos, con su motivo, en el §8 para revisarlos en grupo. Mientras el modelo sea `0.x` se pueden cambiar sin romper nada: todavía no se ha emitido ningún informe.
> **Plantilla:** modelo de puntuación del [SEO Auditor](https://github.com/Digital2DAMLaboral/seo-auditor) del profesor, versión 1.1. Se copia la mecánica, no el contenido SEO.
> **Fuentes del contenido:** [síntesis del apartado 01](../01-estandares-y-referentes/sintesis.md) (dimensiones), tabla de métricas de [`02-estilos-y-tokens.md`](../02-sota/02-estilos-y-tokens.md) y decisiones de [`08-conclusiones.md`](../02-sota/08-conclusiones.md).

---

## 0. Por qué 0–10

El apartado 02 concluye que **no existe una métrica estándar de calidad visual**: la accesibilidad tiene las WCAG y el rendimiento los Core Web Vitals, pero no hay una nota de UI reconocida, y los modelos de IA que puntúan interfaces no explican el motivo. Una nota única y explicada permite:

1. **Comparar webs entre sí** con el mismo criterio.
2. **Seguir la evolución** de una misma web entre versiones.
3. **Priorizar**: qué arreglos suben más la nota.

Para que sea honesta, el modelo cumple estos principios:

| # | Principio | Origen |
|---|---|---|
| P1 | **Reproducible:** la misma página con la misma configuración da el mismo informe. | [Conclusiones del 02](../02-sota/08-conclusiones.md); P1 del profesor |
| P2 | **Descomponible:** toda nota se explica mostrando sus checks y su evidencia literal (valor medido, selector y captura cuando proceda). | «Evidencia sobre declaración»; P2 del profesor |
| P3 | **No penaliza lo no aplicable:** una web sin animaciones no pierde nota en movimiento. | P3 del profesor |
| P4 | **`unknown` no es `fail`:** lo que no se pudo medir se declara y no penaliza. | `AGENTS.md` |
| P5 | **La IA solo detecta, nunca puntúa.** En la v0.1 ningún check usa IA (§5). | [Conclusiones del 02](../02-sota/08-conclusiones.md) |
| P6 | **Referencias configurables:** rejilla, escala tipográfica y límites de paleta son parámetros; si la web publica tokens o variables CSS, se usan como referencia. | [Conclusiones del 02](../02-sota/08-conclusiones.md) |
| P7 | **Los defectos graves mandan:** una página con texto tapado no puede sacar buena nota por tener una paleta ordenada. | P4 del profesor |
| P8 | **Comparabilidad explícita:** solo se comparan auditorías con la misma versión de modelo y la misma configuración. | P5 del profesor |

---

## 1. Los niveles del cálculo

```mermaid
flowchart LR
    N1["Nivel 1<br/>checks por resolución"] --> N2["Nivel 2<br/>agregado de resoluciones"]
    N2 --> N3["Nivel 3<br/>puntuación por dimensión"]
    N3 --> N4["Nivel 4<br/>nota global 0–10"]
    N4 --> N5["Nivel 5<br/>tope por defectos graves"]

    style N1 fill:#e8f0fe,stroke:#4285f4
    style N2 fill:#e8f0fe,stroke:#4285f4
    style N3 fill:#e8f0fe,stroke:#4285f4
    style N4 fill:#e6f4ea,stroke:#34a853
    style N5 fill:#fce8e6,stroke:#ea4335
```

**Alcance de la v0.1: una sola URL**, renderizada en tres resoluciones. Las resoluciones hacen el papel que en el modelo del profesor tienen las páginas. El agregado de varias páginas de una web queda para una versión posterior.

---

### Nivel 1 — Checks individuales

Cada comprobación sigue el contrato del modelo del profesor. Solo entran en la nota los checks medibles automáticamente:

```jsonc
{
  "id": "spacing-on-grid",
  "dimension": "A",              // A … H (ver Nivel 4)
  "peso": 4,                     // 1 (menor) … 5 (crítico)
  "origen": "fuente",            // fuente | proyecto  (de dónde sale el umbral)
  "ambito": "resolucion",        // pagina | resolucion
  "estado": "warn",              // pass | warn | fail | n/a | unknown
  "severidad": "medio",          // critico | alto | medio | bajo (apartado 01, §1.6)
  "resolucion": "movil",         // movil | tableta | escritorio (solo ámbito resolucion)
  "evidencia": "...",            // valor calculado, selector, captura
  "hallazgo": "...",
  "referencia": "inferida"       // tokens | variables-css | config | inferida
}
```

- **`origen`**: `fuente` si el umbral sale de una referencia documentada en los apartados 01 y 02; `proyecto` si es un criterio nuestro. Igual que en el profesor, **un umbral `proyecto` solo admite peso ≤ 3**. La única excepción son los defectos que existen o no existen (desbordamiento, solapamiento, texto cortado): que el defecto ocurra es un hecho objetivo, y solo el tramo de `warn` es criterio nuestro.
- **`referencia`** es propio de este auditor (P6): dice contra qué se comparó el valor. Si no hay tokens ni variables CSS, la escala se infiere del propio inventario y el informe lo declara.

**Valor del estado** (heredado de la plantilla):

| Estado | Significado | Valor | ¿Entra en el denominador? |
|---|---|---|---|
| `pass` | Cumple | `1.0` | Sí |
| `warn` | Cumple a medias | `0.5` | Sí |
| `fail` | No cumple | `0.0` | Sí |
| `n/a` | **No aplica** a esta página (p. ej. sin animaciones) | — | No |
| `unknown` | **No se pudo medir** (timeout, recurso bloqueado, estado imposible de forzar) | — | No, pero se informa |

**Severidad.** Se usa la clasificación del apartado 01: crítica (elementos solapados, texto cortado ilegible, componentes rotos), alta (varios estilos de botón primario, estados interactivos ausentes), media (espaciados fuera de la rejilla, sombras incoherentes) y baja (ajustes cosméticos). La severidad ordena los hallazgos en el informe; el peso es lo que cuenta en la nota.

---

### Nivel 2 — Agregado de resoluciones

El auditor renderiza la página en **móvil, tableta y escritorio** (apartado 02, §2.8). Cada check tiene un **ámbito**:

- **`pagina`**: se evalúa **una sola vez**, porque no depende del ancho de pantalla: análisis estático del CSS (uso de variables, puntos de ruptura) y declaraciones de movimiento.
- **`resolucion`**: se evalúa **en cada resolución**: inventario de estilos calculados, desbordamientos, solapamientos y estados.

```
valor_c (check de página)      = su estado
valor_c (check de resolución)  = Σ (importancia_r × valor_c,r) / Σ (importancia_r)     ← solo resoluciones verificadas y aplicables
```

**`importancia` vale 1 en las tres resoluciones** (media simple). Motivo: no hay datos de tráfico de la web auditada, y favorecer una resolución sin datos sería arbitrario. Se puede configurar, y en ese caso entra en la comparabilidad (§5).

Un check de página cuenta una vez y no infla su peso por repetirse en tres resoluciones.

---

### Nivel 3 — Puntuación por dimensión

```
score_dim = 10 × Σ (peso_c × valor_c) / Σ (peso_c)          ← solo checks aplicables y verificados
```

Dos decimales internos.

---

### Nivel 4 — Nota global (0–10)

Las ocho dimensiones salen de la [síntesis del apartado 01](../01-estandares-y-referentes/sintesis.md):

| Dim | Dimensión | Peso | Qué cubre |
|:---:|---|:---:|---|
| **A** | Rejilla y espaciado | **15 %** | Márgenes, rellenos y separaciones calculados frente a la rejilla |
| **B** | Tipografía | **15 %** | Familias, tamaños, escala y longitud de línea |
| **C** | Color | **15 %** | Tamaño de la paleta aplicada y colores casi idénticos |
| **D** | Iconografía e imágenes | **5 %** | Tamaños de caja de icono e imágenes deformadas |
| **E** | Componentes y estados | **15 %** | Variantes de botón, radios, sombras y estados hover y pulsado |
| **F** | Consistencia con el sistema de diseño | **10 %** | Uso de variables CSS, coincidencia con tokens publicados, puntos de ruptura |
| **G** | Maquetación adaptable | **20 %** | Desbordamientos, solapamientos y texto cortado en cada resolución |
| **H** | Movimiento | **5 %** | Duraciones y curvas de transiciones y animaciones |
| | | **100 %** | |

```
nota_global = Σ (peso_dim × score_dim) / Σ (peso_dim de las dimensiones con score)
```

**Por qué estos pesos** (provisionales, `origen: proyecto`):

- **G pesa más (20 %):** sus defectos rompen la página para el usuario (contenido tapado o cortado), son la severidad crítica del apartado 01 y se detectan sin ambigüedad.
- **A, B, C y E (15 % cada una):** son el núcleo del inventario automático del apartado 02, con automatización alta o, en E, con estados forzados de forma determinista.
- **F (10 %):** mide la adopción del sistema de diseño, pero una parte se solapa con A–C (un color suelto también cuenta en C). Pesa menos para no penalizar dos veces.
- **D y H (5 % cada una):** D tiene automatización parcial en el apartado 01; H falta en muchas páginas (`n/a`) y sus defectos son de severidad baja.

**Lo que no se puntúa aquí** (ver [delimitación](../01-estandares-y-referentes/delimitacion.md)):

- **Contraste de texto (WCAG 1.4.3), foco visible (2.4.7) y tamaño mínimo de objetivos (2.5.8):** los puntúa el grupo de accesibilidad. Por eso `states-present` mide solo **hover y pulsado**; el foco se deja entero a accesibilidad.
- **Estabilidad visual (CLS):** se **mide e informa, pero no puntúa** en la v0.1 hasta acordarlo con el grupo de UX. Así se evita contarla dos veces mientras no haya acuerdo. Si se acuerda que es nuestra, entra en G con el umbral de 0,1 de Lighthouse.

---

### Nivel 4 bis — Dimensiones sin nota

Se hereda la regla de la plantilla, con sus mismos porcentajes. Antes, dos definiciones:

- **Peso verificado de una dimensión** = `Σ peso de los checks verificados / Σ peso de los checks aplicables` (aplicables = `pass`, `warn`, `fail` y `unknown`).
- **Peso sin medir del informe** = `Σ peso_dim de las dimensiones no medidas / Σ peso_dim de las dimensiones que no son «no aplica»`.

| Causa | Cuándo | Efecto en la nota | ¿`estimated`? |
|---|---|---|:---:|
| **No aplica** | Todos sus checks son `n/a` (p. ej. H en una página sin animaciones) | Su peso se reparte entre las demás | No |
| **No medida** | Algún check aplicable, pero ninguno verificado (todos `unknown`) | Su peso se reparte igual, y el informe lo declara | Sí |
| **Peso verificado insuficiente** | Tiene checks verificados, pero su peso verificado es **< 50 %** (exactamente 50 % sí se mide) | `score: null`; `partialScore` solo como diagnóstico | Sí |

- Una dimensión sin nota **nunca cuenta como 0 ni como 10**.
- **Tope de peso sin medir:** si el peso sin medir del informe **supera el 50 %**, no se emite nota global (`score: null`, «Sin nota», motivo `weight-unmeasured>50`).

---

### Nivel 5 — Tope por defectos graves

Los topes se aplican **al final** y solo pueden bajar la nota. Basta con que el defecto aparezca en **una** resolución; el informe dice en cuál.

| Condición | Check que lo detecta | Tope |
|---|---|:---:|
| La página no muestra contenido visible (en blanco) | — (comprobación previa) | **0.0** |
| La hoja de estilos principal devuelve error (4xx/5xx) y la página sale sin estilos | — (comprobación previa) | **2.0** |
| Texto solapado o cortado en **3 o más** elementos | `element-overlap`, `text-clipped` | **5.0** |
| Desbordamiento horizontal de la página | `horizontal-overflow` | **6.0** |

```
nota_final = min(nota_global, tope_más_bajo)
```

**Por qué estos topes** (provisionales, `origen: proyecto`): siguen el escalón de la plantilla. Lo que impide ver la página va a los topes más bajos (0 y 2), igual que una web caída o no indexable. Lo que estropea parte del contenido va al 5. El desbordamiento horizontal va al 6: es un defecto claro en móvil, pero el contenido sigue siendo legible, igual que la falta de HTTPS en el modelo SEO. Con 1 o 2 elementos solapados o cortados no hay tope: el check queda en `warn` y ya resta en G.

Si un recurso no carga por un fallo **nuestro** (timeout o bloqueo), no se aplica ningún tope: la auditoría queda `unknown` (P4).

---

## 2. Escalas y etiquetas

| Rango | Etiqueta | Lectura |
|:---:|---|---|
| **9.0 – 10.0** | 🟢 **Excelente** | Interfaz coherente; solo ajustes cosméticos |
| **7.5 – 8.9** | 🔵 **Muy buena** | Sistema visual claro con alguna inconsistencia aislada |
| **6.0 – 7.4** | 🟡 **Correcta** | Funciona, pero hay deuda visual evidente (paleta, escala, variantes) |
| **4.0 – 5.9** | 🟠 **Deficiente** | Inconsistencias generalizadas o defectos de maquetación |
| **2.0 – 3.9** | 🔴 **Crítica** | Contenido tapado o cortado, página sin estilos |
| **0.0 – 1.9** | ⚫ **Rota** | La página no se puede usar tal como se ve |

Se mantienen los cortes de la plantilla para que las notas de los grupos se lean igual; solo cambian los textos.

**Formato:** 1 decimal en el informe, 2 en el cálculo interno.

---

## 3. Catálogo inicial de checks

**Parámetros por defecto** (configurables, P6):

- Rejilla: la base se **deduce del inventario** entre **4 y 5 px**: se usa la que explica más espaciados. Así una web coherente con 4 px (Material, Fluent) o con 5 px (GOV.UK) no suspende por no usar 8. Los valores de 0 a 2 px no cuentan: son ajustes finos, no pasos de la escala. Un espaciado **encaja** si cumple una de estas tres condiciones:
  1. es múltiplo de la base;
  2. es un **medio paso pequeño**: múltiplo de la mitad de la base y menor que 4 bases (6, 10 o 14 px con base 4). Es lo que hacen Material (4 dp en componentes pequeños) y Tailwind (pasos 1.5, 2.5 y 3.5);
  3. es un **cuarto de la letra** del propio elemento (0,25em, 0,5em, 1em…): las webs que espacian en em, como GOV.UK o Wikipedia, son coherentes aunque en px no salgan números redondos.
- Escala tipográfica: base **16 px**. Entre las razones 1,2, 1,25, 1,333 y 1,5 se elige la que más tamaños explica, con **±1 px** de tolerancia por redondeo. Si hay tokens, se usan ellos.
- Elementos medidos: solo los **visibles** en cada resolución (con tamaño mayor que 0, sin `display: none` ni `visibility: hidden`). Los márgenes `auto` de centrado no cuentan como espaciado.
- **Texto que no se ve:** no cuenta para solapamientos ni cortes el texto oculto para lectores de pantalla (`sr-only`, enlaces «saltar al contenido», `clip`), el que recorta entero su contenedor (menús cerrados, carruseles) ni el desplazado con `text-indent` (botones con icono).
- **Valores casi iguales se agrupan** (±1 px) en iconos y puntos de ruptura: 20 y 21 px son el mismo icono con redondeo de subpíxel, y `max-width: 767px` con `min-width: 768px` es un solo corte.

| Dim | Check | Qué mide | Ámbito | Peso | Origen | pass | warn | fail |
|:---:|---|---|---|:---:|---|---|---|---|
| A | `spacing-on-grid` | % de márgenes, rellenos y `gap` múltiplos de la base | resolución | 4 | fuente (rejilla de 8 puntos, Material, Fluent) | ≥ 90 % | 75–89 % | < 75 % |
| A | `spacing-distinct-values` | Valores de espaciado distintos | resolución | 2 | proyecto | ≤ 16 | 17–24 | > 24 |
| B | `font-family-count` | Familias distintas (sin contar monoespaciadas en `code`/`pre` ni fuentes de iconos) | resolución | 3 | fuente (señal del apartado 02: «más de dos o tres») | ≤ 2 | 3 | ≥ 4 |
| B | `font-size-count` | Tamaños de letra distintos | resolución | 3 | proyecto | ≤ 8 | 9–12 | > 12 |
| B | `font-size-on-scale` | % de tamaños que encajan en la escala | resolución | 3 | fuente (escala modular, Tim Brown) | ≥ 80 % | 60–79 % | < 60 % |
| B | `line-length` | % de párrafos con **75 caracteres por línea como mucho** | resolución | 3 | fuente (Bringhurst) | ≥ 80 % | 60–79 % | < 60 % |
| C | `color-count` | Colores distintos aplicados (texto, fondo y borde; la transparencia no cuenta) | resolución | 3 | proyecto | ≤ 16 | 17–30 | > 30 |
| C | `color-near-duplicates` | Pares de colores con diferencia ΔE2000 < 2 | resolución | 3 | proyecto ⚠️ | 0 | 1–3 | > 3 |
| D | `icon-box-sizes` | Tamaños de caja de icono distintos (`svg`/`img` ≤ 48 px o fuente de iconos) | resolución | 2 | fuente (Carbon: 4 tamaños) | ≤ 3 | 4 | ≥ 5 |
| D | `image-aspect-distortion` | Imágenes con proporción mostrada distinta de la real en más de un 2 %, sin `object-fit` | resolución | 3 | proyecto | 0 | 1 | ≥ 2 |
| E | `button-variants` | Variantes visuales de botón (agrupadas por fondo, color, radio, relleno y fuente calculados) | resolución | 3 | proyecto | ≤ 3 | 4–5 | > 5 |
| E | `states-present` | % de elementos interactivos cuyo hover o pulsado se distingue del estado normal | resolución | 3 | proyecto | ≥ 90 % | 70–89 % | < 70 % |
| E | `radius-count` | Radios de esquina distintos | resolución | 2 | fuente (escala de Material 3: 6 pasos) | ≤ 4 | 5–6 | > 6 |
| E | `shadow-count` | Sombras distintas (`n/a` si no hay) | resolución | 2 | proyecto | ≤ 4 | 5–6 | > 6 |
| F | `css-var-usage` | % de declaraciones de color y medida que usan `var()` | página | 2 | proyecto | ≥ 50 % | 20–49 % | < 20 % |
| F | `token-match` | % de valores aplicados que coinciden con los tokens publicados (`n/a` sin tokens) | página | 4 | fuente (Design Tokens 2025.10; la referencia son los tokens de la propia web) | ≥ 90 % | 70–89 % | < 70 % |
| F | `breakpoint-count` | Anchos de corte distintos en `@media` | página | 2 | proyecto | ≤ 5 | 6–8 | > 8 |
| G | `horizontal-overflow` | El documento es más ancho que la ventana (`scrollWidth > clientWidth`) | resolución | 5 | defecto objetivo | no | — | sí (tope 6.0) |
| G | `element-overlap` | Cajas de texto que se solapan con otro contenido sin intención (se excluyen `position: fixed`/`sticky`) | resolución | 5 | defecto objetivo | 0 | 1–2 | ≥ 3 (tope 5.0) |
| G | `text-clipped` | Texto cortado por su contenedor (`overflow: hidden` con contenido mayor, sin `text-overflow: ellipsis`) | resolución | 5 | defecto objetivo | 0 | 1–2 | ≥ 3 (tope 5.0) |
| H | `motion-duration` | % de duraciones entre 100 y 500 ms (`n/a` sin animaciones; los bucles infinitos no cuentan) | página | 3 | fuente (Nielsen Norman Group, Material) | ≥ 90 % | 70–89 % | < 70 % |
| H | `motion-easing` | % de transiciones con curva no lineal | página | 1 | fuente (Material) | ≥ 90 % | 70–89 % | < 70 % |

> ⚠️ `color-near-duplicates` usa ΔE2000 < 2 como umbral de «el ojo no los distingue». La fuente de ese valor (la diferencia mínima perceptible en CIEDE2000) **todavía no está citada** en el apartado 01: `TODO(fuente)`. Hay que añadirla o cambiar el umbral antes de pasar a `origen: fuente`.

**Se informan pero no puntúan** (no miden lo que ve el usuario sino cómo está escrito el código, y el criterio es «medir lo que se ve»):

| Métrica (apartado 02) | Motivo |
|---|---|
| Especificidad máxima de selectores | Mantenibilidad del código |
| Declaraciones totales frente a únicas | Repetición del código |
| Proporción de `!important` | Conflictos en el código |
| CLS | Pendiente de acuerdo con el grupo de UX (Nivel 4) |
| Foco visible | Lo puntúa el grupo de accesibilidad |

---

## 4. Ejemplo de cálculo

### 4.1 De los checks a una dimensión (A)

| Check | Peso | Móvil | Tableta | Escritorio | `valor_c` |
|---|:---:|:---:|:---:|:---:|:---:|
| `spacing-on-grid` | 4 | pass (1) | pass (1) | warn (0,5) | 0,8333 |
| `spacing-distinct-values` | 2 | warn (0,5) | warn (0,5) | warn (0,5) | 0,5 |

```
score_A = 10 × (4 × 0,8333 + 2 × 0,5) / (4 + 2) = 10 × 4,3333 / 6 = 7,22
```

### 4.2 De las dimensiones a la nota (caso de oro)

| Dim | Score | Peso | Aportación |
|:---:|:---:|:---:|---:|
| A · Rejilla y espaciado | 7.22 | 15 | 108.30 |
| B · Tipografía | 8.00 | 15 | 120.00 |
| C · Color | 6.00 | 15 | 90.00 |
| D · Iconografía e imágenes | 9.00 | 5 | 45.00 |
| E · Componentes y estados | 6.50 | 15 | 97.50 |
| F · Sistema de diseño | 5.00 | 10 | 50.00 |
| G · Maquetación adaptable | 8.00 | 20 | 160.00 |
| H · Movimiento | 7.00 | 5 | 35.00 |
| | | **100** | **705.80** |

```
nota_global = 705.80 / 100 = 7.058  →  7.06 (interno)  →  7.1
```

Sin topes aplicables → **nota final: 7.1 🟡 Correcta**.

### 4.3 Variantes del mismo caso

- **Sin animaciones (H `n/a`):** `(705.80 − 35) / 95 = 7.06 → 7.1`. No cambia porque H estaba cerca de la media, y el informe no es `estimated` porque «no aplica» es legítimo.
- **Con desbordamiento horizontal en móvil:** G baja y además se aplica el tope 6.0 → `min(…, 6.0)` = **6.0 🟡 Correcta**, con el hallazgo del tope en primer lugar del informe.
- **Sin poder forzar estados (E `unknown`):** E queda «no medida» y su 15 % se reparte: `(705.80 − 97.50) / 85 = 7.16 → 7.2 (*)`, con `estimated: true` y motivo `category-unmeasured:E`. La nota **sube** al quitar una dimensión floja: por eso no se compara con informes normales.

---

## 5. Reglas de comparabilidad

1. **Misma versión de modelo** (`scoringModel`).
2. **Misma configuración de referencia:** base de rejilla, escala tipográfica, importancia de resoluciones y **anchos exactos** de móvil, tableta y escritorio. Cambiar la base de 4 a 8 px cambia la nota.
3. **Mismo origen de la referencia** (`referencia`): una nota medida contra tokens oficiales no se compara con una medida contra una escala inferida.
4. **Mismo destino efectivo** tras redirecciones y mismo idioma pedido (`Accept-Language`).
5. **Misma versión mayor del navegador** de Playwright: el renderizado y los estilos calculados pueden cambiar entre versiones.
6. **Mismo entorno** (campo `entorno` del informe: sistema operativo, ancho de la barra de scroll y fuentes del sistema usadas). Visto en una web de prueba el 24/10/2026: la misma página desborda 4 px en tableta en Windows y no desborda en Linux, porque el menú usa una fuente del sistema que mide distinto en cada uno. Por eso las auditorías que se comparan se ejecutan siempre en el mismo contenedor Docker, con fuentes fijas. Si la página usa fuentes del sistema (`entorno.fuentesDelSistema` no vacío), el resultado puede depender de la máquina.
7. **Cobertura suficiente** (§6).
8. **Tolerancia de ruido:** diferencias **< 0,3 puntos** son empate técnico (como en la plantilla).
9. **Detección con IA:** en la v0.1 ningún check la usa; todos se resuelven con estilos calculados. Si en el futuro se usa (p. ej. para agrupar componentes que no son `button`), la detección debe tener una **precisión ≥ 90 %** sobre el conjunto de prueba, con la versión del modelo fijada; por debajo, el check queda `unknown`.

---

## 6. Cobertura y honestidad del dato

```
coverage = checks_verificados / checks_aplicables
```

Se cuentan los pares check × resolución en los checks de ámbito resolución.

- `coverage ≥ 80 %` → nota estándar.
- `coverage < 80 %` → `"estimated": true` y la etiqueta lleva «(*)». No se compara con auditorías de cobertura normal.
- También `estimated: true` si alguna dimensión queda **no medida** (Nivel 4 bis).
- Los motivos se listan en `estimatedReasons` (p. ej. `coverage<0.8`, `category-unmeasured:E`).

---

## 7. Anti-patrones (prohibido en v1)

- **Penalizar dos veces** el mismo defecto: un solapamiento puntúa en G, no también en E; el contraste y el foco los puntúa accesibilidad, no este auditor.
- **Puntuar con IA:** la IA puede proponer «estos tres botones son el mismo componente», pero el `fail` lo decide la regla.
- **Convertir la referencia en verdad absoluta:** una web coherente con base de 4 px no suspende por no usar 8 px.
- **Cambiar pesos o topes sin subir la versión del modelo** (a partir de la `1.0`).
- **Presentar la nota sin el desglose por dimensión, el peso medido y la referencia usada.**
- **Emitir nota global con más del 50 % del peso sin medir.**

---

## 8. Decisiones provisionales para revisar

Son los valores que **no** se justifican con una fuente de los apartados 01 y 02 (en D11, solo los cortes marcados como `proyecto`). Se han propuesto para poder cerrar el modelo y calcular el ejemplo; el grupo puede cambiarlos mientras el modelo sea `0.x`.

| # | Decisión | Valor propuesto | Motivo |
|:---:|---|---|---|
| D1 | Valores de estado | 1 / 0,5 / 0 | Heredado de la plantilla |
| D2 | Escala de pesos de check | 1–5; `proyecto` ⇒ ≤ 3, salvo defectos objetivos | Heredado de la plantilla |
| D3 | Pesos de dimensión | A 15, B 15, C 15, D 5, E 15, F 10, G 20, H 5 | Nivel 4 |
| D4 | Topes | En blanco 0.0, sin estilos 2.0, ≥ 3 solapados/cortados 5.0, desbordamiento 6.0 | Nivel 5 |
| D5 | Resoluciones | Importancia 1 en las tres; el tope se aplica con que aparezca en una | Nivel 2 |
| D6 | Porcentajes | 50 % peso mínimo, 50 % peso sin medir máximo, 80 % cobertura, 0,3 de empate | Heredados de la plantilla |
| D7 | Alcance | Una URL; varias páginas en una versión posterior | Encaja con el esqueleto de punta a punta |
| D8 | Etiquetas | Cortes de la plantilla, textos adaptados a UI | §2 |
| D9 | CLS | Se informa, no puntúa, hasta acordarlo con UX | Evita contarla dos veces |
| D10 | Estados | Solo hover y pulsado; el foco es de accesibilidad | Evita solaparse con WCAG 2.4.7 |
| D11 | Cortes de cada check | Tabla del §3 | Criterio del proyecto salvo donde hay fuente |
| D12 | Métricas de código | Especificidad, repetición y `!important` solo se informan | Criterio: medir lo que se ve |
| D13 | IA | No se usa en la v0.1; si se usa, precisión ≥ 90 % | La IA detecta, no puntúa |
| D14 | **Abierta: ¿puntuación gradual?** | Hoy pass/warn/fail = 1 / 0,5 / 0, con saltos bruscos | Ver abajo |

**D14 — Puntuación gradual entre umbrales (sin decidir).** En una web de prueba, un 67 % de espaciados en rejilla daba `fail` (0) en las tres resoluciones y la dimensión A se quedaba en 1,11 (antes de la revisión de más abajo), casi la misma nota que con un 10 %. Alternativa: que el valor del check sea continuo entre los umbrales. Por ejemplo, en `spacing-on-grid`, 0 por debajo del 50 %, 1 a partir del 90 % y lineal entre medias (67 % → 0,43). Ventaja: la nota refleja cuánto falta. Inconveniente: se aparta de la plantilla del profesor y pierde la lectura sencilla de pass/warn/fail. Se decide en grupo; si se adopta, sube a modelo `0.2`.

**Línea de lectura:** el corte es solo por arriba (75). El borrador ponía 45–75, pero al probar con webs reales salía siempre suspenso en móvil: en 375 px con letra de 16 px no caben 45 caracteres, y en columnas o tarjetas las líneas cortas son normales.

**Primer piloto (24/10/2026, 5 webs).** Las notas salen razonables (example.com 8.4, gov.uk 8.2, carbondesignsystem.com 8.3, m3.material.io 8.6, lne.es 6.0 con tope por desbordamiento de 2 px en tableta). Pero dos checks suspenden a un sistema de diseño serio, y por la regla de abajo **hay que revisarlos**:

- `font-size-on-scale`: la escala de Carbon (12, 14, 16, 20, 24, 28, 32, 42…) no es modular; es progresiva a mano. ¿Aceptar también escalas «de pasos» o bajar su peso?
- `motion-duration`: Carbon usa 70 ms en sus micro-interacciones (`fast-01`), por debajo de los 100 ms de Nielsen Norman Group. ¿Bajar el mínimo a 50 ms?

**Revisión de la dimensión A (25/10/2026).** Casi todas las webs sacaban muy mala nota en rejilla y espaciado. Se analizaron 8 webs (Carbon, Material, GitHub, Stripe, GOV.UK, Wikipedia, Apple y una web propia de prueba) desglosando cada espaciado fuera de la rejilla. El auditor medía bien, pero la regla era demasiado estricta:

- **Medios pasos.** Stripe y GitHub usan 6, 10 y 14 px, que son pasos legítimos de Tailwind y Material, y contaban como fallo.
- **Espaciado en em.** GOV.UK (letra de 19 px) y Wikipedia (13–14 px) espacian en fracciones de la letra; en px salen 19, 6,5 o 14,5 y contaban como fallo.
- **`spacing-distinct-values` suspendía a todas:** el máximo de 12 lo superaban hasta Carbon (14 valores) y Material (15). Pasa a 16 / 24, por encima de los 13 pasos de la escala de Carbon.
- **Fallo de medición:** un ajuste de 2,2 px se redondeaba a 2 px y sí contaba. Ahora la exclusión de 0–2 px se aplica después de redondear.

| Web | Nota A antes | Nota A después |
|---|:---:|:---:|
| carbondesignsystem.com | 8.33 | 10.00 |
| m3.material.io | 8.89 | 10.00 |
| gov.uk | 4.44 | 7.22 |
| github.com | 6.67 | 7.78 |
| stripe.com | 3.33 | 6.67 |
| Web propia de prueba | 1.11 | 5.00 |
| es.wikipedia.org | 0.00 | 2.22 |
| apple.com/es | 0.56 | 1.11 |

En la misma revisión apareció un falso positivo grave en `element-overlap`, que ponía el tope de 5.0 a Wikipedia, Stripe y Apple. Tenía tres causas, ya corregidas:

- Se comparaba la caja total de cada texto: un enlace partido en dos líneas abarcaba las dos líneas enteras y «tapaba» a sus vecinos. Ahora se compara línea contra línea.
- El mismo texto pintado dos veces en capas, como hace Stripe para el degradado de su titular, contaba como solapamiento.
- Las capas ocultas con opacidad 0 en un contenedor padre (ilustraciones animadas) se medían como visibles. Ahora la opacidad se acumula desde los padres.

**Limitación conocida:** las ilustraciones hechas con HTML (paneles y móviles «de mentira» en portadas como la de Stripe) cuentan como interfaz e inflan colores, botones e iconos.

Los sistemas de diseño conocidos ya aprueban, y las webs con espaciado de verdad improvisado siguen abajo. La web de prueba usa 18, 9 y 3 px, que no encajan en ninguna escala. Apple usa valores impares (9,5, 11, 21 o 17 px) que el modelo no sabe explicar: es un caso a mirar en el piloto ampliado.

**Para validar los cortes del §3** antes de la `1.0`: auditar 8–10 webs variadas (una con sistema de diseño conocido, como un sitio de Material o Carbon, y varias sin él). Si una web con sistema de diseño suspende un check, el corte está mal, como hizo el profesor con su piloto de nueve webs.

---

## 9. Cambios del modelo

| Versión | Cambio | Fecha |
|---|---|---|
| `0.1` (corrección 3) | `element-overlap` compara línea a línea, ignora el mismo texto en capas y la opacidad se acumula desde los padres. Sin informes publicados: no sube la versión. | 25/10/2026 |
| `0.1` (corrección 2) | Dimensión A: medios pasos pequeños y cuartos de la letra cuentan como rejilla; `spacing-distinct-values` pasa de 12/20 a 16/24; la exclusión de 0–2 px se aplica tras redondear. Sin informes publicados: no sube la versión. | 25/10/2026 |
| `0.1` (corrección) | Tras el primer piloto: base de rejilla deducida (4 o 5 px) y sin contar 0–2 px; `line-length` solo penaliza líneas largas; se excluye el texto que no se ve; agrupación ±1 px en iconos y cortes; corregida la aportación de A en el caso de oro (108.30). Sin informes publicados: no sube la versión. | 24/10/2026 |
| `0.1` | Borrador completo: cinco niveles, ocho dimensiones con pesos, cuatro topes, 22 checks con umbral, caso de oro 7.1. Valores provisionales listados en el §8. | 24/10/2026 |

> A partir de la versión `1.0`, cualquier cambio de pesos, topes o checks de alto impacto obliga a subir la versión y a marcar los informes antiguos como no comparables.
