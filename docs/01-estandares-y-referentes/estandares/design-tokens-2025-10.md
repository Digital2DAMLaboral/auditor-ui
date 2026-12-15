# Design Tokens Specification 2025.10

> Estándar de la comunidad (no es una Recomendación oficial del W3C). Formato de referencia para comparar una web con su sistema de diseño.

| Campo | Valor |
|---|---|
| Nombre | Design Tokens Specification (formato de tokens de diseño) |
| Organismo | Design Tokens Community Group (DTCG), grupo comunitario alojado en el W3C |
| Versión | 2025.10, primera versión estable, publicada el 28 de octubre de 2025 |
| Tipo | Informe de grupo comunitario: no sigue el proceso de estandarización del W3C, pero cuenta con el respaldo de la industria |
| Participantes | Más de 20 editores y autores de organizaciones como Adobe, Google, Microsoft, Meta y Figma |
| Acceso | Libre y gratuito |

## Qué es

Un **token de diseño** es una decisión de diseño con nombre: «el color primario es este azul», «el espaciado medio son 16 px». La especificación define un **formato JSON común** para guardar esas decisiones, de modo que distintas herramientas (de diseño, de desarrollo, de documentación) las puedan leer y escribir sin conversiones. Antes de esta versión cada herramienta usaba su propio formato.

## Contenido principal

- **Estructura de un token:** cada token tiene un tipo (`$type`), un valor (`$value`) y, opcionalmente, una descripción (`$description`).
- **Grupos:** los tokens se organizan en grupos anidados (por ejemplo, `color.marca.primario`).
- **Alias:** un token puede apuntar a otro con la sintaxis `{grupo.token}`. Así se construye la jerarquía habitual:
  - **Primitivos:** el valor bruto (`azul.500 = #1D4ED8`).
  - **Semánticos:** el propósito (`color.accion.primaria = {azul.500}`).
  - **De componente:** el uso concreto (`boton.primario.fondo = {color.accion.primaria}`).
- **Tipos:** valores simples como color, dimensión, familia tipográfica, peso tipográfico, duración, curva de aceleración o número, y tipos compuestos como borde, sombra, transición, degradado o tipografía.
- **Temas y marcas:** soporte para varios temas (claro, oscuro, alto contraste) y varias marcas a partir del mismo conjunto.
- **Color moderno:** admite espacios de color como Display P3 y oklch, además de los de CSS Color 4.

## Ejemplo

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

Un gestor de tokens lo convierte en CSS como `--espaciado-4: 16px` y `--boton-relleno: var(--espaciado-4)`.

## Herramientas que lo implementan

- **Implementaciones de referencia:** Style Dictionary, Tokens Studio y Terrazzo.
- **Herramientas que lo soportan o lo están incorporando:** Penpot, Figma, Sketch, Framer, Knapsack, Supernova y zeroheight.
- **Estado en Figma:** exportación nativa anunciada en 2025; a mediados de 2026 seguía desplegándose y sin cubrir los tokens compuestos (tipografía, sombras).

## Uso en el auditor

- Si la web auditada **publica sus tokens** en este formato, el auditor los usa como referencia oficial: compara los colores, tamaños y espaciados que aparecen en pantalla con los definidos y señala los que no corresponden a ningún token.
- Si la web **expone variables CSS** pero no un archivo de tokens, el auditor las trata como tokens implícitos.
- Si no hay ninguna de las dos cosas, la escala de referencia se **infiere** del inventario de estilos de la propia página, y el informe lo declara.
- El propio auditor puede usar este formato para guardar su configuración de referencia (rejilla, escala tipográfica, paleta permitida), de forma que se pueda importar desde Figma o Penpot.

## Límites

- No es obligatorio ni universal: la mayoría de webs no publican sus tokens. El auditor no puede penalizar que no existan, solo usarlos cuando estén.
- Describe el formato, no la calidad: un sistema de tokens mal diseñado sigue siendo válido según la especificación.

## Fuentes

- [Design Tokens Community Group (W3C) (2025). Design Tokens specification reaches first stable version](https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/) — enlace comprobado 2026-12-15
- [Design Tokens Community Group](https://www.designtokens.org/) — enlace comprobado 2026-12-15
- [Terrazzo. DTCG Tokens](https://terrazzo.app/docs/guides/dtcg/) — enlace comprobado 2026-12-15
- [La Fleche, S. Even Figma isn't sure about its own design tokens. DEV Community](https://dev.to/slafleche/even-figma-isnt-sure-about-its-own-design-tokens-4mko) — enlace comprobado 2026-12-15
