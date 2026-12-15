# Otros referentes: Atlassian, Shopify Polaris y GOV.UK

> Guías de diseño de referencia. Se agrupan en un único documento porque su aportación al auditor es más puntual que la de los cuatro grandes sistemas.

## Atlassian Design System

| Campo | Valor |
|---|---|
| Organización | Atlassian (Jira, Confluence, Trello) |
| Interés para el auditor | Documentación pública y detallada de sus **tokens de diseño** |

Atlassian publica un sistema de tokens con nombres semánticos muy explícitos (por ejemplo, tokens de color separados por uso: texto, fondo, borde e icono, y por estado). Es uno de los mejores ejemplos públicos de cómo pasar de colores sueltos a una paleta organizada por función, y de cómo migrar un producto grande de valores escritos a mano a tokens.

**Uso en el auditor:** modelo de nomenclatura semántica para el informe; cuando el auditor detecte colores sueltos, puede recomendar una organización por roles similar.

## Shopify Polaris

| Campo | Valor |
|---|---|
| Organización | Shopify |
| Interés para el auditor | Sistema de diseño de una plataforma de comercio electrónico usado por miles de desarrolladores externos |

Polaris define los componentes, tokens y patrones que deben seguir las aplicaciones que se integran en el panel de Shopify. Es un ejemplo de sistema de diseño que sirve para mantener la **consistencia entre productos hechos por equipos distintos**, que es justo el problema que mide la dimensión de consistencia del auditor.

**Uso en el auditor:** referencia de cómo documentar componentes con sus estados y variantes permitidas.

## GOV.UK Design System

| Campo | Valor |
|---|---|
| Organización | Government Digital Service, Gobierno del Reino Unido |
| Interés para el auditor | Componentes y patrones **probados con usuarios reales** y documentados con criterios explícitos |

Es un referente internacional en diseño de servicios públicos digitales. Destaca por sus formularios, mensajes de error y lenguaje claro, y porque cada componente documenta cuándo usarlo, cuándo no y qué se aprendió en las pruebas con usuarios. Usa una escala de espaciado y una tipografía propias, aplicadas con mucha disciplina.

**Uso en el auditor:** ejemplo de cómo justificar un criterio visual con evidencia. La parte de formularios y lenguaje corresponde sobre todo a los grupos de UX y accesibilidad; al auditor de UI le interesa su coherencia visual (espaciado, tipografía y estados de los componentes).

## Fuentes

- [Atlassian. Atlassian Design System, Design tokens](https://atlassian.design/foundations/tokens/design-tokens) — enlace comprobado 2026-12-15
- [Shopify. Polaris](https://polaris.shopify.com/) — enlace comprobado 2026-12-15
- [Government Digital Service. GOV.UK Design System](https://design-system.service.gov.uk/) — enlace comprobado 2026-12-15
