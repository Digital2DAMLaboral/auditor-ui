# Metodologías de auditoría visual

> Apartado 1.6 de la documentación del auditor de UI.

- **Inventario de interfaz** (Brad Frost, 2013): capturar y agrupar todos los componentes de un producto (botones, campos, tarjetas, iconos, colores, tipografías) para hacer visibles las variantes innecesarias. Es el punto de partida de casi toda auditoría de UI.
- **Atomic Design** (Brad Frost, 2016): organiza la interfaz en átomos, moléculas, organismos, plantillas y páginas. Permite auditar de abajo arriba: si los átomos son inconsistentes, todo lo construido encima lo será.
- **Deuda visual:** diferencia entre el sistema de diseño previsto y lo que hay realmente en producción. Se manifiesta en valores escritos a mano en lugar de tokens, estilos que se sobrescriben entre sí, variantes duplicadas de un mismo componente y desbordamientos de maquetación.
- **Clasificación de hallazgos por severidad:** **crítica** (elementos solapados, texto cortado ilegible, componentes rotos), **alta** (varios estilos de botón primario, estados interactivos ausentes), **media** (espaciados fuera de la rejilla, sombras incoherentes) y **baja** (ajustes cosméticos).

## Fuentes

- [Frost, B. (2013). Interface Inventory](https://bradfrost.com/blog/post/interface-inventory/) — enlace comprobado 2026-12-15
- [Frost, B. (2016). *Atomic Design*](https://atomicdesign.bradfrost.com/) — enlace comprobado 2026-12-15
