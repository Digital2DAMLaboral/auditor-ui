# Análisis comparativo y huecos detectados

> Apartado 2.7 del estado del arte del auditor de UI.

| Capacidad | Analizadores de CSS | Regresión visual | Adopción de sistema | IA de diseño | Nuestro auditor |
|---|---|---|---|---|---|
| Analiza la web publicada | Parcial | Sí | No | Sí | Sí |
| Mide lo que realmente se ve | No | Sí | No | Sí | Sí |
| Inventario de colores, tipografía y espaciado | Sí | No | No | No | Sí |
| Estados de los componentes | No | Parcial | No | No | Sí |
| Diagnostica sin versión de referencia | Sí | No | Sí | Sí | Sí |
| Nota global de 0 a 10 | No | No | No | Opaca | Sí, desglosada |
| Reproducible | Sí | Sí | Sí | No | Sí |
| Necesita el código fuente | Solo el CSS | No | Sí | No | No |

*Comparativa de capacidades entre las soluciones existentes y el auditor propuesto.*

Los huecos que justifican el proyecto son:

- **Ninguna herramienta abierta da un diagnóstico visual completo de una web publicada.** Los analizadores de CSS leen el código pero no lo que se ve, y la regresión visual ve la pantalla pero solo compara versiones.
- **No existe una métrica estándar de calidad visual.** A diferencia de la accesibilidad (WCAG) o del rendimiento (Core Web Vitals), no hay una nota de UI reconocida. Los modelos de IA que puntúan lo hacen sin explicar el motivo.
- **La consistencia con el sistema de diseño solo se mide desde dentro**, con acceso al código fuente. Un auditor externo puede inferirla a partir del inventario de estilos realmente aplicados.

## Fuentes

Síntesis de los apartados 2.2 a 2.6; las fuentes de cada herramienta están en su fichero:
[estilos y tokens](./02-estilos-y-tokens.md), [regresión visual](./03-regresion-visual.md), [fallos de maquetación](./04-fallos-maquetacion.md), [adopción del sistema de diseño](./05-adopcion-sistema-diseno.md) e [IA](./06-ia-evaluacion-visual.md).
