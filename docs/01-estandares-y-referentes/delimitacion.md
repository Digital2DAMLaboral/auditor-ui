# Delimitación del área

> Apartado 1.1 de la documentación del auditor de UI.

La familia tiene otros dos auditores: experiencia de usuario ([auditor-ux](https://github.com/Digital2DAMLaboral/auditor-ux)) y accesibilidad ([auditor-wcag](https://github.com/Digital2DAMLaboral/auditor-wcag)). Para no duplicar trabajo, el auditor de UI se limita a lo que se puede observar en la **presentación visual**. Hay zonas frontera que conviene declarar desde el principio:

| Aspecto | Área responsable | Tratamiento en el auditor de UI |
|---|---|---|
| Rejilla, espaciado, tipografía, color, iconografía, componentes, estados visuales y movimiento | UI (este grupo) | Núcleo del auditor: se mide y puntúa. |
| Contraste mínimo de texto (WCAG 1.4.3) [1], foco visible (2.4.7) [2] y tamaño mínimo de los objetivos (2.5.8) [3] | Accesibilidad | No se puntúa aquí, para no penalizar dos veces. Se reutiliza el resultado del grupo de accesibilidad cuando exista. |
| Flujos de tarea, arquitectura de la información, carga cognitiva y satisfacción | UX | Fuera de alcance. |
| Estabilidad visual mientras carga la página (saltos de maquetación, métrica CLS) [4] | Compartido, **pendiente de acordar con UX** | Se mide y se informa, pero no puntúa hasta que haya acuerdo. |

*Delimitación del área de UI frente a las áreas de UX y accesibilidad.*

Los tres criterios de accesibilidad tienen un umbral o una condición propios de WCAG 2.2, y por eso los evalúa ese grupo: un contraste mínimo de 4,5:1 para el texto normal y 3:1 para el grande [1], un indicador de foco visible al navegar con teclado [2] y objetivos de al menos 24 × 24 px CSS, con excepciones [3].

Con esta delimitación, el auditor evalúa **ocho dimensiones**: rejilla y espaciado, tipografía, color, iconografía e imágenes, componentes y estados, consistencia con el sistema de diseño, maquetación adaptable y movimiento. Los referentes de cada una están en la [síntesis](./sintesis.md).

## Fuentes

1. [Understanding SC 1.4.3: Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) — W3C, WCAG 2.2, consultado 2026-12-15.
2. [Understanding SC 2.4.7: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) — W3C, WCAG 2.2, consultado 2026-12-15.
3. [Understanding SC 2.5.8: Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) — W3C, WCAG 2.2, consultado 2026-12-15.
4. [Cumulative Layout Shift (CLS)](https://web.dev/articles/cls) — Google, web.dev, consultado 2026-12-15.
