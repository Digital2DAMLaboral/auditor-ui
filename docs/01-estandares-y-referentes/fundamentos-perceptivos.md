# Fundamentos perceptivos

> Apartado 1.2 de la documentación del auditor de UI.

La evaluación visual se apoya en principios de la percepción humana que explican por qué una interfaz se entiende o confunde.

## Principios de agrupación

Los principios de la Gestalt (Wertheimer, 1923) [1] describen cómo agrupamos lo que vemos. En una interfaz:

- **Proximidad:** los elementos cercanos se perciben como un grupo [2]. Por eso el espacio interior de un componente debe ser menor que la separación con el siguiente, y esta menor que la separación entre secciones.
- **Semejanza:** los elementos con la misma función deben compartir forma, color y tipografía. Dos botones primarios con distinto radio de esquina sugieren funciones distintas.
- **Continuidad:** la alineación en rejilla guía la mirada sin saltos.
- **Región común:** un contenedor (tarjeta, panel, fondo) agrupa sin necesidad de texto. No es uno de los principios originales de la Gestalt: lo propuso Palmer en 1992 [3][4].

## Jerarquía visual

Tamaño, peso, color y posición indican qué es más importante. Una pantalla con demasiados elementos de igual peso no tiene jerarquía. `TODO(fuente)`

## Patrones de lectura en pantalla

Los estudios de seguimiento ocular de Nielsen Norman Group describen el **patrón en F**: los usuarios leen primero en horizontal la parte superior del contenido, después hacen un segundo recorrido horizontal más corto y, por último, recorren en vertical el lado izquierdo [5]. La propia fuente avisa de que es **uno** de varios patrones de lectura, no el único.

Otros modelos, como el patrón en Z o el diagrama de Gutenberg, se usan como guías de composición. `TODO(fuente)`

## Ley de Fitts

El tiempo para alcanzar un objetivo depende de su distancia y de su tamaño (Fitts, 1954) [6]. En UI justifica que las acciones principales sean grandes y estén cerca de donde está la atención del usuario. Los tamaños mínimos los fija WCAG y corresponden al grupo de accesibilidad (ver [delimitación](./delimitacion.md)).

## Qué se usa en la métrica

| Principio | Uso en la [métrica](../03-sistema-de-metrica/puntuacion.md) |
|---|---|
| Proximidad y continuidad | Dimensiones A (rejilla y espaciado) y G (maquetación adaptable). |
| Semejanza | Dimensión E (variantes de botón, radios y sombras). |
| Región común, jerarquía y patrones de lectura | No se miden: no hay todavía una comprobación automática y determinista. |
| Ley de Fitts | No se mide aquí: el tamaño de los objetivos es del grupo de accesibilidad. |

## Fuentes

1. [Untersuchungen zur Lehre von der Gestalt. II](https://doi.org/10.1007/BF00410640) — Wertheimer, M. (1923), *Psychologische Forschung* 4, 301-350. Ficha bibliográfica consultada 2026-12-15.
2. [Proximity Principle in Visual Design](https://www.nngroup.com/articles/gestalt-proximity/) — Harley, A., Nielsen Norman Group, 2020, consultado 2026-12-15.
3. [Common region: A new principle of perceptual grouping](https://doi.org/10.1016/0010-0285%2892%2990014-S) — Palmer, S. E. (1992), *Cognitive Psychology* 24(3), 436-447. Ficha bibliográfica consultada 2026-12-15.
4. [The Principle of Common Region: Containers Create Groupings](https://www.nngroup.com/articles/common-region/) — Harley, A., Nielsen Norman Group, 2020, consultado 2026-12-15.
5. [F-Shaped Pattern of Reading on the Web: Misunderstood, But Still Relevant](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/) — Pernice, K., Nielsen Norman Group, 2017, consultado 2026-12-15.
6. [The information capacity of the human motor system in controlling the amplitude of movement](https://doi.org/10.1037/h0055392) — Fitts, P. M. (1954), *Journal of Experimental Psychology* 47(6), 381-391. Ficha bibliográfica consultada 2026-12-15.
