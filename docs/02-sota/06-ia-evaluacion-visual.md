# Inteligencia artificial aplicada a la evaluación visual

> Apartado 2.6 del estado del arte del auditor de UI.

La investigación reciente ha empezado a entrenar modelos específicos para juzgar la calidad visual de una interfaz a partir de capturas de pantalla:

| Trabajo | Qué aporta | Lectura |
|---|---|---|
| **UIClip** (Wu y otros; Carnegie Mellon y Apple; UIST 2024) | Modelo que recibe una captura de pantalla y una descripción, y devuelve una puntuación de calidad de diseño y sugerencias de mejora. Entrenado con capturas reales, variantes con defectos generados de forma sintética y valoraciones humanas. En la evaluación con 12 diseñadores fue el modelo con mayor concordancia con su ordenación. | Demuestra que se puede puntuar la calidad visual con un modelo, pero su nota es opaca: no explica qué regla falla. |
| **UICrit** (Duan y otros; UC Berkeley y Google; UIST 2024) | Conjunto de datos con 3059 críticas de diseño y valoraciones de 983 interfaces móviles, hechas por siete diseñadores expertos. Usado como ejemplos en las instrucciones de un modelo de lenguaje, mejoró en un 55 % la calidad de sus críticas de diseño. | Un modelo genérico mejora mucho cuando se le dan ejemplos de expertos y se le pide señalar zonas concretas de la pantalla. |
| **Modelos de lenguaje generales con visión** (GPT, Gemini, Claude) | Pueden comentar una captura y proponer mejoras. Según los datos recopilados por Nielsen Norman Group en 2026, las herramientas de auditoría con IA rondan entre el 50 % y el 70 % de acierto, y un modelo sin método específico puede bajar al 20 %. | Útiles como apoyo, pero no fiables para puntuar de forma reproducible. |
| **Applitools Eyes** (comercial) | Comparación visual con IA para regresión. | Aplicación industrial madura, limitada a detectar cambios. |

*Estado del arte de la IA en la evaluación visual de interfaces.*

La conclusión más sólida de estos trabajos coincide con la de Baymard Institute: la IA rinde bien **detectando patrones** (qué es un botón, qué es una tarjeta, qué iconos forman un grupo) y mal **emitiendo juicios** de calidad sin reglas explícitas. El enfoque más fiable combina IA para identificar elementos y reglas medibles para valorarlos.

## Fuentes

- [Wu, J. y otros (2024). UIClip: A Data-driven Model for Assessing User Interface Design](https://arxiv.org/abs/2404.12500) — enlace comprobado 2026-12-15
- [Duan, P. y otros (2024). UICrit: Enhancing Automated Design Evaluation with a UI Critique Dataset](https://arxiv.org/abs/2407.08850) — enlace comprobado 2026-12-15
- [Moran, K. (2026). Demand Accuracy in Your AI Tools: Lessons from Baymard Institute. Nielsen Norman Group](https://www.nngroup.com/articles/baymard-ai-tool-accuracy/) — enlace comprobado 2026-12-15
