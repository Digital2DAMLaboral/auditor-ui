# Fluent 2 (Microsoft)

> Guía de diseño de referencia. Sistema de diseño multiplataforma de Microsoft.

| Campo | Valor |
|---|---|
| Organización | Microsoft |
| Versión | Fluent 2 (sucesor de Fluent Design System, presentado con Windows 10) |
| Plataformas | Web, Windows, iOS y Android |
| Implementaciones | Fluent UI React (v9), Fluent UI Web Components, y bibliotecas para Windows y móvil |
| Recursos | Fluent System Icons (código abierto), kits para Figma |

## Principios visuales

Fluent 2 busca una experiencia coherente entre todos los productos de Microsoft (Office, Teams, Windows) y todas las plataformas. Usa la luz, la profundidad y los materiales para expresar jerarquía, y pone el foco en la accesibilidad y la adaptación a cada dispositivo.

## Rasgos y valores de referencia

| Aspecto | Qué define Fluent 2 | Valor útil para el auditor |
|---|---|---|
| **Espaciado** | Escala basada en una unidad de 4 px. | Otra escala de referencia válida, compatible con la rejilla de 8 puntos. |
| **Tipografía** | Familia Segoe UI (Segoe UI Variable en Windows) y una rampa tipográfica con estilos con nombre. | Jerarquía basada en estilos cerrados. |
| **Color y temas** | Tokens de color semánticos con temas claro, oscuro y alto contraste. | Coherencia de los tokens entre temas. |
| **Materiales** | **Mica**, una superficie opaca que toma un tinte sutil del fondo de escritorio, y **Acrylic**, un material translúcido con desenfoque para superficies temporales. | Referencia de cómo expresar capas sin sombras duras. |
| **Forma** | Tokens de radio de esquina con pocos valores. | Pocos radios y uso consistente por tipo de componente. |
| **Iconos** | Fluent System Icons en variantes regular y relleno, en varios tamaños. | Un mismo conjunto de iconos con variantes coherentes. |

## Aclaración sobre efectos antiguos

El efecto **Reveal Highlight**, en el que el puntero iluminaba los bordes de los controles cercanos, pertenecía a la primera versión de Fluent (Windows 10) y **ya no forma parte de Fluent 2**. Algunas fuentes, incluidas respuestas generadas por IA, todavía lo presentan como actual.

## Uso en el auditor

- Su biblioteca Fluent UI React publica los tokens como variables, lo que la convierte en un caso de prueba útil para la lectura de tokens implícitos.
- Refuerza que la base de espaciado (4 u 8 px) debe ser un parámetro configurable del auditor.

## Límites

- Como el resto de guías, es una referencia de coherencia, no un estilo obligatorio.

## Fuentes

- [Microsoft. Fluent 2 Design System](https://fluent2.microsoft.design/) — enlace comprobado 2026-12-15
- [Microsoft. Fluent UI](https://github.com/microsoft/fluentui) — enlace comprobado 2026-12-15
- [Microsoft. Fluent System Icons](https://github.com/microsoft/fluentui-system-icons) — enlace comprobado 2026-12-15
