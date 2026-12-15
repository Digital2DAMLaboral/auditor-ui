# Material Design 3 (Google)

> Guía de diseño de referencia. No es una norma, pero fija valores concretos que la industria toma como punto de comparación.

| Campo | Valor |
|---|---|
| Organización | Google |
| Versión | Material Design 3 (también llamado Material You), ampliado en 2025 con Material 3 Expressive |
| Plataformas | Android, web y Flutter |
| Implementaciones | Material Web (componentes web), Jetpack Compose, Flutter, Material Components for Android |
| Licencia de la documentación | Pública y gratuita |

## Principios visuales

Material 3 se basa en la personalización y la expresividad: la interfaz se adapta a los colores del usuario o de la marca y comunica jerarquía mediante color, forma y movimiento. Material 3 Expressive, presentado en 2025, refuerza el uso del color, las formas y el movimiento para dar más personalidad sin perder usabilidad.

## Rasgos y valores de referencia

| Aspecto | Qué define Material 3 | Valor útil para el auditor |
|---|---|---|
| **Color** | Esquemas generados a partir de un color base mediante paletas tonales. Roles con nombre: primario, secundario, terciario, superficie, error, y sus variantes «on» para el contenido encima. | Comprobar si la paleta de una web se organiza en roles coherentes o es una colección de tonos sueltos. |
| **Tipografía** | Escala de 15 estilos: cinco roles (display, headline, title, body y label), cada uno en tamaño grande, mediano y pequeño. | Una jerarquía completa cabe en unos 15 estilos; muchos más indican falta de escala. |
| **Forma** | Escala de esquinas con nombre: ninguna (0), extra pequeña (4 px), pequeña (8 px), mediana (12 px), grande (16 px), extra grande (28 px) y completa. Expressive añade pasos intermedios. | Los radios de una web deberían agruparse en pocos valores de una escala. |
| **Elevación** | Seis niveles (0 a 5). La elevación se expresa sobre todo con tonos de superficie y no solo con sombras. | Sombras con pocos niveles y una misma dirección de luz. |
| **Espaciado y rejilla** | Rejilla basada en múltiplos de 8 dp, con una base de 4 dp para ajustes finos (iconos y texto). | Base de la convención de la [rejilla de 8 puntos](../convenciones-industria.md). |
| **Objetivos táctiles** | Mínimo recomendado de 48 × 48 dp. | Frontera con accesibilidad (WCAG 2.5.8 fija 24 × 24 px). |
| **Movimiento** | Tokens de duración (de cortos a extra largos) y curvas de aceleración con nombre (estándar y enfatizada). | Las animaciones deberían usar pocas duraciones y curvas consistentes. |
| **Iconos** | Material Symbols: fuente de iconos variable con ejes de relleno, peso, grado y tamaño óptico. | Iconos de un mismo conjunto, con el mismo peso y estilo. |

## Uso en el auditor

- Referencia por defecto para las escalas de forma, elevación y tipografía cuando la web no publica sus propios tokens.
- Ejemplo de cómo un sistema convierte decisiones visuales en tokens con nombre, que el auditor puede leer si la web los usa.

## Límites

- Es un estilo concreto, no la única forma correcta de diseñar. El auditor no penaliza que una web no se parezca a Material; solo usa sus valores como referencia de coherencia cuando no hay otra.

## Fuentes

- [Google. Material Design 3](https://m3.material.io/) — enlace comprobado 2026-12-15
- [Google. Material Design 3, Shape](https://m3.material.io/styles/shape/corner-radius-scale) — enlace comprobado 2026-12-15
- [Google. Material Design 3, Motion](https://m3.material.io/styles/motion/overview) — enlace comprobado 2026-12-15
