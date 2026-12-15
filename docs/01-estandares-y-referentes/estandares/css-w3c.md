# Especificaciones CSS del W3C

> Estándar formal. Base técnica del auditor: definen cómo se expresan en la web los valores visuales que el auditor lee y mide.

| Campo | Valor |
|---|---|
| Organismo | W3C (World Wide Web Consortium), CSS Working Group |
| Tipo | Especificaciones técnicas web, organizadas en módulos independientes |
| Estado | Cada módulo tiene su propio nivel de madurez (borrador, recomendación candidata, recomendación) |
| Acceso | Libre y gratuito |

## Qué es

CSS no es una única especificación, sino un conjunto de **módulos** que evolucionan por separado. Juntos definen el lenguaje con el que se describe el aspecto de cualquier página web. Para un auditor de UI son la referencia técnica de lo que puede medir: qué propiedades existen, qué valores admiten y cómo se calcula el valor final de cada elemento.

## Módulos relevantes para el auditor

| Módulo | Qué define | Uso en el auditor |
|---|---|---|
| **CSS Color Module Level 4** | Formatos de color (hexadecimal, rgb, hsl) y espacios modernos como lab, lch y oklch, pensados para que las diferencias numéricas se parezcan a las que percibe el ojo. | Normalizar todos los colores a un mismo espacio y medir si dos colores se distinguen o son casi idénticos. |
| **CSS Values and Units** | Unidades de longitud (px, rem, em, %, vw…) y cómo se convierten. | Pasar todos los tamaños a píxeles calculados para compararlos con la escala de referencia. |
| **CSS Custom Properties for Cascading Variables** | Variables CSS (`--nombre` y `var()`). | Detectar si la web usa variables o tokens, y qué valores tienen. |
| **CSS Box Model, Flexbox y Grid** | Márgenes, rellenos, separaciones (`gap`) y sistemas de maquetación. | Medir el espaciado real entre elementos y detectar desbordamientos. |
| **Media Queries Level 4 y 5** | Adaptación según el ancho de pantalla y preferencias del usuario, como modo oscuro (`prefers-color-scheme`) o movimiento reducido (`prefers-reduced-motion`). | Analizar los puntos de ruptura del diseño adaptable y si se respetan las preferencias de tema y movimiento. |
| **CSS Transitions y Animations** | Duración, retardo y curva de aceleración de transiciones y animaciones. | Medir duraciones y curvas de la dimensión de movimiento. |
| **CSSOM** (CSS Object Model) | Interfaz para que un programa lea los estilos, incluido `getComputedStyle()`, que devuelve el valor final aplicado a cada elemento. | Es la vía por la que el auditor, con Playwright, obtiene los estilos calculados de la página renderizada. |

## Por qué importa el valor calculado

Un mismo elemento puede recibir estilos de muchas reglas a la vez. El navegador resuelve la cascada, la herencia y las variables y obtiene un **valor calculado** único. El auditor mide ese valor, no lo que está escrito en el CSS, porque es lo que realmente ve el usuario. Esta decisión se justifica en el estado del arte ([análisis de estilos y tokens](../../02-sota/02-estilos-y-tokens.md)).

## Límites y frontera con otros grupos

- Las especificaciones dicen cómo se escribe y se calcula el estilo, no si el resultado es bueno. La valoración la aportan la ISO 9241-112, las convenciones de la industria y el sistema de métrica.
- `prefers-reduced-motion` también aparece en WCAG (criterio 2.3.3, nivel AAA). Si el grupo de accesibilidad lo evalúa, el auditor de UI no lo puntúa para no contarlo dos veces.

## Fuentes

- [W3C. CSS Working Group, lista de especificaciones](https://www.w3.org/Style/CSS/specs.en.html) — enlace comprobado 2026-12-15
- [W3C. CSS Color Module Level 4](https://www.w3.org/TR/css-color-4/) — enlace comprobado 2026-12-15
- [W3C. CSS Custom Properties for Cascading Variables Module Level 1](https://www.w3.org/TR/css-variables-1/) — enlace comprobado 2026-12-15
- [W3C. Media Queries Level 5](https://www.w3.org/TR/mediaqueries-5/) — enlace comprobado 2026-12-15
- [W3C. CSS Object Model (CSSOM)](https://www.w3.org/TR/cssom-1/) — enlace comprobado 2026-12-15
