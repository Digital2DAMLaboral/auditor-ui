# Síntesis: dimensiones y referentes

> Apartado 1.7 de la documentación del auditor de UI.

| Dimensión | Referentes principales | Automatizable |
|---|---|---|
| Rejilla y espaciado | Gestalt (proximidad), ISO 9241-125, rejilla de 8 puntos | Alta: valores de margen, relleno y separación calculados por el navegador. |
| Tipografía | ISO 9241-125, escala modular, Bringhurst | Alta: familias, tamaños, pesos, interlineado y longitud de línea. |
| Color | ISO 9241-112 (discriminabilidad), sistemas de diseño | Alta: inventario y agrupación de colores; uso semántico, parcial. |
| Iconografía e imágenes | Material Symbols, SF Symbols, Fluent Icons | Parcial: tamaños y proporciones; estilo, con análisis de imagen. |
| Componentes y estados | Atomic Design, sistemas de diseño | Parcial: variantes de un mismo componente y estados forzados en el navegador. |
| Consistencia con el sistema de diseño | Design Tokens 2025.10, ISO 9241-112 (consistencia) | Alta si la web publica sus tokens o usa variables CSS; si no, se infiere del inventario. |
| Maquetación adaptable | Especificaciones CSS, Gestalt (continuidad) | Alta: desbordamientos, solapamientos y saltos de maquetación en varias resoluciones. |
| Movimiento | Material Design, Nielsen Norman Group | Alta: duraciones y curvas declaradas. |

*Dimensiones del auditor de UI, referentes y grado de automatización.* Las fuentes de cada referente están en su ficha, enlazada desde el [índice](./README.md).
