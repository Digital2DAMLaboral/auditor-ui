# Convenciones de la industria

> Apartado 1.4 de la documentación del auditor de UI. Son convenciones, no normas: el auditor las usa como valores de referencia configurables.

La mayoría de los criterios de calidad visual no son normas, sino **convenciones** muy extendidas. El auditor las usará como valores de referencia configurables, nunca como obligaciones:

| Convención | Valor de referencia | Origen | Medible automáticamente |
|---|---|---|---|
| **Rejilla de 8 puntos** | Espaciados y tamaños múltiplos de 8 px, con submúltiplos de 4 px para ajustes finos | Bryn Jackson, «The 8-Point Grid» (2016); Material Design usa 8 dp con base de 4 dp | Sí: porcentaje de márgenes y rellenos fuera de la escala |
| **Escala tipográfica modular** | Tamaños derivados de una base (normalmente 16 px) multiplicada por una razón fija, como 1,25 o 1,333 | Tim Brown, «More Meaningful Typography» (A List Apart, 2011) | Sí: número de tamaños distintos y si siguen una razón |
| **Longitud de línea** | Entre 45 y 75 caracteres por línea en texto de lectura | Robert Bringhurst, The Elements of Typographic Style | Sí: caracteres por línea en bloques de texto |
| **Interlineado** | Entre 1,4 y 1,6 veces el tamaño de letra en texto continuo; menor en titulares | Práctica tipográfica habitual | Sí: valor calculado de line-height |
| **Paleta limitada y semántica** | Pocos colores base con un significado fijo (marca, éxito, aviso, error) | Sistemas de diseño (Material, Carbon, Fluent) | Sí: número de colores únicos y agrupación por similitud |
| **Matriz de estados** | Todo control interactivo define reposo, hover, foco, pulsado, desactivado y, si aplica, carga, error y vacío | Sistemas de diseño; Brad Frost, Atomic Design (2016) | Parcial: se pueden forzar estados en el navegador y comparar capturas |
| **Duración del movimiento** | Animaciones de interfaz entre 100 y 500 ms; curvas de aceleración no lineales | Nielsen Norman Group; guías de movimiento de Material Design | Sí: duraciones y curvas declaradas en transiciones y animaciones |
| **Iconografía homogénea** | Misma caja (por ejemplo, 24 × 24 px), mismo grosor de trazo y mismo estilo (lineal o relleno) | Material Symbols, SF Symbols, Fluent Icons | Parcial: tamaños de caja sí; estilo de trazo, con análisis de imagen |

*Convenciones de la industria para la capa visual y su grado de automatización.*

## Fuentes

- [Jackson, B. (2016). The 8-Point Grid](https://spec.fm/specifics/8-pt-grid) — enlace comprobado 2026-12-15
- [Brown, T. (2011). More Meaningful Typography. A List Apart](https://alistapart.com/article/more-meaningful-typography/) — enlace comprobado 2026-12-15
- Bringhurst, R. *The Elements of Typographic Style*. Hartley & Marks. — libro; TODO(fuente): falta edición y página del rango de caracteres por línea.
- [Frost, B. (2016). *Atomic Design*](https://atomicdesign.bradfrost.com/) — enlace comprobado 2026-12-15
- [Google. Material Design 3, Motion](https://m3.material.io/styles/motion/overview) — enlace comprobado 2026-12-15
- [Nielsen Norman Group. Executing UX Animations: Duration and Motion Characteristics](https://www.nngroup.com/articles/animation-duration/) — enlace comprobado 2026-12-15
