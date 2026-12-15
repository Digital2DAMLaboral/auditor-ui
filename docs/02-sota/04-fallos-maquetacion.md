# Detección de fallos de maquetación

> Apartado 2.4 del estado del arte del auditor de UI.

Un fallo de maquetación es un defecto que se ve sin comparar con nada: texto tapado, contenido cortado o una página más ancha que la pantalla. Hay tres vías para detectarlos.

| Vía | Qué detecta | Automatizable | Límite |
|---|---|---|---|
| Herramientas del navegador | Rejillas, flexbox, desbordamientos, estilos calculados y estados forzados | Sí, mediante el protocolo de depuración | Dan datos, no un veredicto |
| ReDeCheck (investigación) | Cinco tipos de fallo de diseño adaptable | Sí | Solo fallos entre anchos de pantalla; no puntúa |
| CLS | Saltos de los elementos durante la vida de la página | Sí | Solo mide estabilidad |

## Herramientas del navegador

Las DevTools de Chrome [1] y de Firefox [2] permiten inspeccionar rejillas y estilos calculados. Son manuales, pero Chrome expone esa información mediante el **Chrome DevTools Protocol**, que incluye una orden para forzar estados como *hover* o foco (`CSS.forcePseudoState`) [3]. Playwright da acceso a ese protocolo, aunque **solo en navegadores basados en Chromium** [4].

## Investigación académica

**ReDeCheck** (Walsh, Kapfhammer y McMinn) analiza una página en un rango de anchos y detecta fallos de diseño adaptable **sin necesitar una versión de referencia** [5]. Distingue cinco tipos de fallo, entre ellos la colisión entre elementos [6].

Es la diferencia clave con las [pruebas de regresión visual](./03-regresion-visual.md), que solo detectan cambios respecto a una captura que se da por buena.

## Métrica CLS

**Cumulative Layout Shift** mide la mayor ráfaga de saltos inesperados de los elementos durante toda la vida de la página [7]. El valor es bueno hasta **0,1** y malo por encima de **0,25**, medido en el percentil 75 de las visitas. En laboratorio solo se miden los saltos que ocurren durante la carga, así que puede dar menos que con usuarios reales [7].

## Qué decisiones salen de aquí

- El desbordamiento horizontal, el texto solapado y el texto cortado se pueden comprobar con reglas fijas. Forman la **dimensión G** de la [métrica](../03-sistema-de-metrica/puntuacion.md), la de más peso.
- Hay que medir en varios anchos: un fallo puede aparecer en tableta y no en móvil ni en escritorio.
- Forzar estados ata el auditor a Chromium. Con otro motor, ese check quedaría como `unknown`, que no penaliza.
- El CLS se informa, pero no puntúa hasta acordarlo con el grupo de UX (ver [delimitación](../01-estandares-y-referentes/delimitacion.md)).

## Fuentes

1. [Inspect CSS grid layouts](https://developer.chrome.com/docs/devtools/css/grid) — Google, Chrome for Developers, consultado 2026-12-15.
2. [CSS Grid Inspector: Examine grid layouts](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_grid_layouts/index.html) — Mozilla, Firefox Source Docs, consultado 2026-12-15.
3. [Chrome DevTools Protocol, dominio CSS](https://chromedevtools.github.io/devtools-protocol/tot/CSS/) — Google, versión *tot*, consultado 2026-12-15.
4. [BrowserContext: newCDPSession](https://playwright.dev/docs/api/class-browsercontext) — Microsoft, Playwright, consultado 2026-12-15.
5. [Automated layout failure detection for responsive web pages without an explicit oracle](https://doi.org/10.1145/3092703.3092712) — Walsh, T. A., Kapfhammer, G. M. y McMinn, P., ISSTA 2017, 192-202. Ficha bibliográfica consultada 2026-12-15.
6. [ReDeCheck, repositorio](https://github.com/redecheck/redecheck) — licencia MIT, consultado 2026-12-15.
7. [Cumulative Layout Shift (CLS)](https://web.dev/articles/cls) — Google, web.dev, consultado 2026-12-15.
