# Análisis de hojas de estilo y tokens

> Apartado 2.2 del estado del arte del auditor de UI.

El primer grupo de herramientas trabaja sobre el código que define el aspecto de una web: las hojas de estilo CSS y los **tokens de diseño** (las variables con nombre que guardan los colores, tamaños y espaciados oficiales de un sistema de diseño). Se pueden agrupar en cuatro familias según su objetivo:

- **Analizadores de CSS:** miden una hoja de estilos ya escrita y sacan estadísticas. Sirven para **diagnosticar** la deuda visual.
- **Linters de estilos:** revisan el código mientras se escribe y bloquean los valores que no cumplen las reglas. Sirven para **prevenir** la deuda visual.
- **Gestores de tokens:** guardan las decisiones de diseño en un formato común y las convierten en código para cada plataforma. Son la **fuente de verdad** contra la que comparar.
- **Comprobadores en herramientas de diseño:** revisan el archivo de diseño (Figma, Penpot) antes de que llegue a código.

Antes de ver cada familia conviene fijar una distinción que condiciona todo el apartado. El **análisis estático** lee el código CSS tal como está escrito. El **análisis de estilos calculados** pregunta al navegador qué valor final tiene cada elemento visible después de aplicar todas las reglas, herencias y variables. Los dos miden cosas distintas y, como se verá al final, el auditor necesita ambos.

## Analizadores de CSS

**Project Wallace** es la herramienta de referencia en este grupo. Su núcleo es la librería de código abierto **@projectwallace/css-analyzer** (licencia MIT, versión 9 en el momento de redactar este documento), que funciona tanto en Node.js como en el navegador. Calcula más de cien métricas agrupadas en siete categorías: hoja de estilos, reglas arroba (at-rules), reglas, selectores, declaraciones, propiedades y valores. Además del análisis, ofrece:

- **Extracción de tokens implícitos:** a partir del CSS deduce qué colores, tamaños de letra, familias tipográficas, interlineados, sombras o radios usa realmente la web, aunque no estén declarados como variables. Es, en la práctica, un inventario de interfaz automático a nivel de código.
- **wallace-cli:** la misma librería desde la terminal, apta para scripts e integración continua.
- **Comparación entre versiones:** permite ver si un cambio en el código ha añadido colores nuevos, ha subido la especificidad o ha duplicado declaraciones.
- **Plugin para Stylelint:** convierte algunas de sus métricas en reglas que fallan si se supera un límite.

**CSS Stats** es un servicio web de código abierto más antiguo y sencillo. Dada una URL, descarga sus hojas de estilo y resume el número de reglas, selectores, colores, familias tipográficas, tamaños de letra y valores de margen y relleno. Es muy visual y útil para una primera impresión, pero tiene menos métricas y menos mantenimiento que Project Wallace.

**CSS Overview de Chrome DevTools** es un panel integrado en el navegador Chrome desde la versión 96, presentado como función en vista previa. A diferencia de los anteriores, trabaja sobre la **página renderizada**, por lo que refleja lo que realmente se aplica. Genera un informe con cinco secciones: resumen general, colores agrupados por uso (fondo, texto, bordes) junto con los textos de bajo contraste, información tipográfica agrupada por tamaño, peso e interlineado, declaraciones sin efecto y consultas de medios (media queries) ordenadas por uso. Su limitación es que es manual: no tiene interfaz de línea de comandos ni informe exportable.

La tabla siguiente resume las métricas que ofrecen estos analizadores y qué revela cada una sobre la calidad visual. Las señales de alerta son orientativas; los umbrales concretos se fijarán y justificarán en el sistema de métrica del apartado 03.

| Métrica | Qué revela | Señal de alerta orientativa |
|---|---|---|
| **Colores únicos** | Tamaño real de la paleta. | Decenas de tonos, muchos casi idénticos entre sí (por ejemplo, varios grises que el ojo no distingue). |
| **Tamaños de letra únicos** | Si existe una escala tipográfica o se elige el tamaño en cada caso. | Más tamaños de los que puede justificar una jerarquía, o valores sin relación entre sí (13, 14, 15, 17 px). |
| **Familias tipográficas** | Coherencia de la identidad tipográfica. | Más de dos o tres familias, o la misma familia escrita de varias formas. |
| **Valores de margen y relleno** | Si el espaciado sigue una escala o una rejilla. | Muchos valores que no son múltiplos de la unidad base (por ejemplo, 13 px o 27 px en una rejilla de 8). |
| **Radios de esquina y sombras** | Coherencia de la forma y de la elevación. | Varios radios para el mismo tipo de componente; sombras con distintas direcciones o difuminados. |
| **Uso de variables (var())** | Grado de adopción de tokens. | Colores y medidas escritos a mano en lugar de referenciar variables. |
| **Declaraciones con !important** | Estilos que se pisan entre sí. | Proporción alta: indica conflictos y parches acumulados. |
| **Especificidad máxima de selectores** | Dificultad para mantener y sobrescribir estilos. | Selectores con identificadores o cadenas muy largas. |
| **Declaraciones totales frente a únicas** | Repetición de código. | Gran diferencia: el mismo estilo copiado en muchos sitios en vez de reutilizado. |
| **Puntos de ruptura (media queries) distintos** | Coherencia del diseño adaptable. | Muchos anchos de corte diferentes (por ejemplo, 767, 768, 770 y 800 px). |

*Métricas de los analizadores de CSS y su interpretación para la auditoría de UI.*

## Linters de estilos

**Stylelint** es el linter de CSS de referencia, de código abierto. Incluye reglas propias útiles para la consistencia visual, como limitar las unidades permitidas (unit-allowed-list), prohibir !important (declaration-no-important), limitar la especificidad de los selectores (selector-max-specificity) o vetar valores concretos en ciertas propiedades (declaration-property-value-disallowed-list). Su ecosistema de extensiones añade dos especialmente relevantes para una auditoría de UI:

- **stylelint-declaration-strict-value:** obliga a que propiedades como color, background-color, font-size o z-index usen siempre una variable o token, nunca un valor escrito a mano.
- **stylelint-scales:** comprueba que los valores pertenecen a una escala definida: tamaños de letra, espaciados, radios, pesos tipográficos, interlineados, etc.

Un ejemplo ilustrativo de configuración que aplicaría las convenciones del apartado 01 (rejilla de 8 puntos y uso obligatorio de variables) sería el siguiente; la sintaxis exacta de cada regla depende de la versión de la extensión:

```json
{
  "plugins": ["stylelint-declaration-strict-value", "stylelint-scales"],
  "rules": {
    "scale-unlimited/declaration-strict-value": ["/color$/", "font-size"],
    "scales/space": [[4, 8, 16, 24, 32, 48, 64], { "unit": "px" }],
    "declaration-no-important": true
  }
}
```

La limitación de los linters es que actúan **durante el desarrollo**: necesitan acceso al código fuente y que el equipo los haya configurado. No sirven para auditar desde fuera una web ya publicada, pero sus reglas son un buen modelo de comprobaciones automáticas y bien definidas.

## Gestores de tokens de diseño

La especificación **Design Tokens 2025.10**, descrita en [design-tokens-2025-10.md](../01-estandares-y-referentes/estandares/design-tokens-2025-10.md), define un formato JSON común para guardar las decisiones de diseño. Cada token tiene un tipo ($type) y un valor ($value), y puede hacer referencia a otro token mediante un alias. Así se construye la jerarquía de tokens primitivos, semánticos y de componente que usan los sistemas de diseño. Un ejemplo simplificado:

```json
{
  "espaciado": {
    "4": { "$type": "dimension", "$value": { "value": 16, "unit": "px" } }
  },
  "boton": {
    "relleno": { "$type": "dimension", "$value": "{espaciado.4}" }
  }
}
```

Un gestor de tokens convierte ese archivo en código para cada plataforma. En CSS el resultado serían variables como **--espaciado-4: 16px** y **--boton-relleno: var(--espaciado-4)**. Las herramientas principales son:

- **Style Dictionary:** creada en Amazon y de código abierto, es la herramienta más extendida. Desde su versión 4 admite el formato de la especificación y genera CSS, SCSS, JavaScript, Android o iOS desde un único origen.
- **Terrazzo:** herramienta de código abierto más reciente, diseñada desde el principio sobre el formato de la especificación. Valida los tokens y genera código.
- **Tokens Studio:** extensión para Figma que gestiona tokens y los sincroniza con repositorios de código. Ha colaborado con Penpot para llevar los tokens nativos a esa herramienta.
- **Penpot:** herramienta de diseño de código abierto con tokens nativos. Admite tokens de color, dimensión, espaciado, tamaño, radio de borde, opacidad, sombra y tipografía, entre otros, y sigue el formato de la especificación, por lo que se pueden exportar sin conversión.
- **Figma (variables):** Figma gestiona tokens mediante sus variables. En 2025 anunció la exportación nativa en el formato de la especificación; a mediados de 2026 seguía desplegándose y todavía no cubría los tokens compuestos, como la tipografía o las sombras.

Para un auditor, el valor de estas herramientas es indirecto pero importante: si una web publica sus tokens o los expone como variables CSS, el auditor tiene una **referencia oficial** con la que comparar lo que realmente aparece en pantalla. Sin tokens, la referencia debe inferirse a partir del propio inventario de estilos.

## Comprobadores en herramientas de diseño

**Design Lint** es una extensión de código abierto para Figma que recorre el archivo de diseño y marca las capas cuyos rellenos, bordes, efectos o textos no están vinculados a un estilo o variable del sistema. Existen extensiones similares para revisar componentes desvinculados de la biblioteca o valores sueltos. Su ventaja es que detectan la inconsistencia antes de que llegue al código; su limitación, que solo ven el diseño y no la web publicada, que es lo que el usuario realmente usa.

## Comparativa

| Herramienta | Entrada | Ve lo que se aplica | Automatizable | Licencia | Utilidad para nuestro auditor |
|---|---|---|---|---|---|
| **Project Wallace** | CSS descargado | No | Sí (librería y CLI) | MIT | **Alta:** métricas de deuda en el código y extracción de tokens implícitos. |
| **CSS Stats** | URL (descarga el CSS) | No | Limitado | Código abierto | Baja: lo cubre Project Wallace con más detalle. |
| **CSS Overview (Chrome)** | Página renderizada | Sí | No | Gratuito (navegador) | **Media:** modelo de qué medir sobre la página renderizada; los mismos datos se obtienen con Playwright. |
| **Stylelint y extensiones** | Código fuente | No | Sí | MIT | Media: modelo de reglas; no se puede aplicar a una web ajena sin su código. |
| **Style Dictionary, Terrazzo** | Tokens (JSON) | No aplica | Sí | Apache 2.0 / MIT | Media: lectura de los tokens de referencia si la web los publica. |
| **Penpot, Figma, Tokens Studio** | Archivo de diseño | No aplica | Parcial | Varía | Baja: el auditor trabaja sobre la web publicada, no sobre el diseño. |
| **Design Lint** | Archivo de Figma | No aplica | No | Código abierto | Baja: mismo motivo. |

*Comparativa de herramientas de análisis de estilos y tokens.*

## Limitaciones y valoración para el auditor

El análisis estático del CSS tiene limitaciones que hacen que, por sí solo, no baste para auditar una interfaz:

- **Mide código que quizá no se usa.** Los frameworks como Bootstrap o Tailwind incluyen cientos de clases y colores que la página nunca aplica. Una hoja de estilos puede declarar cuarenta colores y que en pantalla solo aparezcan doce.
- **No ve los estilos que no están en hojas de estilo.** Los estilos escritos directamente en el HTML, los generados por JavaScript (CSS-in-JS) o los que añaden componentes de terceros pueden escapar al análisis.
- **No sabe a qué elemento pertenece cada valor.** Saber que existe un tamaño de letra de 13 px no dice si lo usa un aviso legal o el botón principal, y la gravedad no es la misma.

Por eso el auditor combinará las dos aproximaciones:

- **Análisis estático con @projectwallace/css-analyzer** sobre las hojas de estilo descargadas, para medir la deuda visual del código: uso de variables, !important, especificidad y repetición. Al ser una librería de JavaScript, se invocaría como proceso externo desde Python, igual que el SEO Auditor de referencia hace con Lighthouse.
- **Análisis de estilos calculados con Playwright** sobre la página renderizada en varias resoluciones, recorriendo los elementos visibles y leyendo su estilo final. Es la misma información que muestra CSS Overview, pero automatizada y reproducible. De aquí saldrá la nota de las dimensiones de color, tipografía y espaciado.
- **Comparación con tokens**, cuando la web los publique en formato de la especificación o como variables CSS. Si no hay tokens, la escala de referencia se inferirá del propio inventario y se declarará así en el informe.

Las reglas de Stylelint servirán de inspiración para definir comprobaciones precisas, y la tabla de métricas de la sección «Analizadores de CSS» será la base de las comprobaciones de inventario del apartado 03.

## Fuentes

- [OpenReplay. Audit your stylesheet with Project Wallace](https://blog.openreplay.com/audit-stylesheet-project-wallace/) — enlace comprobado 2026-12-15
- [Project Wallace. @projectwallace/css-analyzer (npm, licencia MIT)](https://www.jsdelivr.com/package/npm/@projectwallace/css-analyzer) — enlace comprobado 2026-12-15
- [Chrome for Developers. CSS Overview: Identify potential CSS improvements](https://developer.chrome.com/docs/devtools/css-overview) — enlace comprobado 2026-12-15
- [Stylelint. Awesome Stylelint](https://stylelint.io/awesome-stylelint) — enlace comprobado 2026-12-15
- [Design Tokens Community Group (W3C) (2025). Design Tokens specification reaches first stable version](https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/) — enlace comprobado 2026-12-15
- [Terrazzo. DTCG Tokens](https://terrazzo.app/docs/guides/dtcg/) — enlace comprobado 2026-12-15
- [Penpot. Design Tokens, guía de usuario](https://help.penpot.app/user-guide/design-tokens/) — enlace comprobado 2026-12-15
- [La Fleche, S. Even Figma isn't sure about its own design tokens. DEV Community](https://dev.to/slafleche/even-figma-isnt-sure-about-its-own-design-tokens-4mko) — enlace comprobado 2026-12-15
