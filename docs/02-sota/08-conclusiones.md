# Conclusiones para el diseño del auditor

> Apartado 2.8 del estado del arte del auditor de UI.

A partir de los referentes del apartado 01 y del estado del arte, el auditor de UI se apoyará en estas decisiones, que se desarrollarán en los apartados 03 y 04:

- **Medir lo que se ve, no solo el código:** renderizar la página con Playwright en varias resoluciones (móvil, tableta y escritorio) y leer los estilos calculados por el navegador de cada elemento visible.
- **Inventario automático como núcleo:** número de colores, tamaños de letra, familias, pesos, espaciados, radios de esquina y sombras distintos, y qué proporción encaja en una escala coherente.
- **Estados y maquetación:** forzar los estados hover, foco y pulsado mediante el protocolo de depuración del navegador, y detectar desbordamientos, solapamientos y saltos de maquetación en cada resolución.
- **Referencias configurables:** la rejilla de 8 puntos, la escala tipográfica o los límites de colores serán parámetros, no verdades absolutas. Si la web publica sus tokens en formato Design Tokens 2025.10, se comparará contra ellos.
- **IA solo para detectar, nunca para puntuar:** podrá usarse para agrupar componentes parecidos o clasificar iconos, con precisión medida sobre un conjunto de prueba. La nota saldrá solo de reglas con evidencia, siguiendo los principios del SEO Auditor de referencia: «unknown no es fail» y «evidencia sobre declaración».
- **Coordinación con los otros grupos:** contraste, foco visible y tamaño de objetivos los puntúa el grupo de accesibilidad; la estabilidad visual (CLS) se acordará con el grupo de UX para no contarla dos veces.

## Fuentes

- Repositorio de referencia del profesor: SEO Auditor (Digital2DAMLaboral/seo-auditor), AGENTS.md y docs/adr/.
