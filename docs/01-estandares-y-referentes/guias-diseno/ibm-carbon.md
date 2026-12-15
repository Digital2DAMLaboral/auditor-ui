# Carbon Design System (IBM)

> Guía de diseño de referencia. Especialmente útil por su documentación pública de tokens y por estar pensada para aplicaciones con mucha densidad de datos.

| Campo | Valor |
|---|---|
| Organización | IBM |
| Licencia | Código abierto (Apache 2.0) |
| Implementaciones | Componentes para React, Web Components, Angular, Vue y Svelte (algunas mantenidas por la comunidad) |
| Recursos | Fuente IBM Plex, biblioteca de iconos, kits para Figma |

## Principios visuales

Carbon está diseñado para software profesional: paneles de control, analítica y herramientas en la nube. Prioriza la claridad, la productividad y la precisión sobre la decoración. Su aspecto es sobrio, con esquinas rectas o casi rectas y una rejilla estricta.

## Rasgos y valores de referencia

| Aspecto | Qué define Carbon | Valor útil para el auditor |
|---|---|---|
| **Rejilla** | «2x Grid»: rejilla basada en duplicaciones sucesivas de una unidad base, que ordena columnas, márgenes y tamaños. | Ejemplo de rejilla estricta y documentada. |
| **Espaciado** | Escala de espaciado con tokens numerados que va de 2 px a 160 px, con pasos basados en múltiplos de 2 y 4 px (2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 160). | Escala de referencia alternativa a la rejilla de 8 puntos. |
| **Tipografía** | Familia IBM Plex. Dos conjuntos tipográficos: productivo (interfaces densas) y expresivo (contenidos y marketing). | Una misma marca puede tener dos escalas, pero cada una debe ser coherente. |
| **Color y temas** | Cuatro temas cerrados: White y Gray 10 (claros), Gray 90 y Gray 100 (oscuros). Cada token semántico tiene su equivalente en los cuatro temas. | Referencia de cómo los tokens semánticos garantizan consistencia entre temas. |
| **Forma** | Esquinas rectas o con radios mínimos. | Coherencia de forma muy estricta. |
| **Movimiento** | Dos estilos: productivo (rápido y discreto) y expresivo (más visible), con tokens de duración de rápidos a lentos. | Pocas duraciones con nombre y uso coherente según el contexto. |
| **Iconos** | Iconos en tamaños fijos (16, 20, 24 y 32 px) con un estilo de trazo común. | Iconos en pocos tamaños de caja estandarizados. |

## Uso en el auditor

- Su escala de espaciado y sus tokens están documentados públicamente: son un buen caso de prueba para comprobar que el auditor reconoce una web construida con un sistema de diseño real.
- Demuestra que la rejilla de referencia debe ser **configurable**: Carbon usa una escala distinta de la de Material y ambas son correctas.

## Límites

- Su estética sobria responde a un tipo de producto concreto (software corporativo). El auditor no valora el estilo, solo la coherencia con la escala que la web usa.

## Fuentes

- [IBM. Carbon Design System](https://carbondesignsystem.com/) — enlace comprobado 2026-12-15
- [IBM. Carbon, 2x Grid](https://carbondesignsystem.com/elements/2x-grid/overview/) — enlace comprobado 2026-12-15
- [IBM. Carbon, Spacing](https://carbondesignsystem.com/elements/spacing/overview/) — enlace comprobado 2026-12-15
- [IBM. Carbon, Themes](https://carbondesignsystem.com/elements/themes/overview/) — enlace comprobado 2026-12-15
