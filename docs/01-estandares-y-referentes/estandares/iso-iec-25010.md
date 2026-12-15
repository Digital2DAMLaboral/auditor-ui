# ISO/IEC 25010: Modelo de calidad del producto software

> Estándar formal. Aporta el vocabulario de calidad reconocido para nombrar la dimensión visual del auditor.

| Campo | Valor |
|---|---|
| Nombre completo | ISO/IEC 25010, *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model* |
| Organismos | ISO e IEC (Comisión Electrotécnica Internacional) |
| Versión | 2023 (sustituye a la edición de 2011) |
| Tipo | Norma internacional de calidad del software, de aplicación voluntaria |
| Acceso | De pago |

## Qué es

Define un modelo para describir y evaluar la calidad de un producto software mediante características y subcaracterísticas. Es la referencia más usada en ingeniería del software para hablar de calidad con un vocabulario común. Forma parte de la familia SQuaRE (normas ISO/IEC 25000).

## Cambios de la versión 2023 que afectan a la UI

| Antes (2011) | Ahora (2023) | Consecuencia para el auditor |
|---|---|---|
| Característica **usabilidad** | Pasa a llamarse **capacidad de interacción** | El área de interfaz se nombra con el término actual de la norma. |
| Subcaracterística **estética de la interfaz de usuario** | Sustituida por **compromiso del usuario** (user engagement) | La norma ya no habla de «estética» en abstracto, sino de si la presentación resulta atractiva y motiva el uso. |
| Subcaracterística **accesibilidad** | Dividida en **inclusividad** y **asistencia al usuario** | Corresponde al grupo de accesibilidad. |
| — | Nueva subcaracterística **autodescriptividad** | Una interfaz cuyos elementos muestran por sí mismos qué son y cómo se usan. Relacionada con estados visuales e iconografía clara. |

## Relación con el auditor de UI

- **Compromiso del usuario:** es la subcaracterística que más se acerca a la calidad visual. La norma no da forma de medirla automáticamente; el auditor la aproxima mediante indicadores objetivos de coherencia y orden visual, que son condición necesaria para una presentación atractiva.
- **Autodescriptividad:** se relaciona con la [matriz de estados](../convenciones-industria.md) de los componentes (un botón debe parecer un botón y reaccionar visualmente) y con la coherencia de la iconografía.
- **Reconocibilidad de la adecuación** (appropriateness recognizability): que el usuario reconozca para qué sirve cada elemento. Se apoya en la consistencia externa con las convenciones de los sistemas de diseño.

## Límites y frontera con otros grupos

- Es un modelo de calidad general: no fija métodos de medida ni umbrales. Su papel en el auditor es de **marco y vocabulario**, no de fuente de comprobaciones.
- La mayoría de subcaracterísticas de la capacidad de interacción (facilidad de aprendizaje, operabilidad, protección frente a errores) son terreno del grupo de UX, y la inclusividad, del grupo de accesibilidad.

## Fuentes

- [arc42 Quality Model. ISO 25010 update 2023](https://quality.arc42.org/articles/iso-25010-update-2023) — enlace comprobado 2026-12-15
- [arc42 Quality Model. Interaction capability](https://quality.arc42.org/qualities/interaction-capability) — enlace comprobado 2026-12-15
