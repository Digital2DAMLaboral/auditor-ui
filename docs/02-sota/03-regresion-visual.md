# Pruebas de regresión visual

> Apartado 2.3 del estado del arte del auditor de UI.

La regresión visual compara capturas de pantalla entre dos versiones y marca las diferencias. Es la técnica más extendida en empresas para controlar la calidad visual en integración continua:

- **BackstopJS** y las comparaciones de capturas de **Playwright**: código abierto, comparación píxel a píxel con un margen de tolerancia.
- **Chromatic** (de los creadores de Storybook) y **Percy** (BrowserStack): servicios que capturan cada componente o página en varios navegadores y resoluciones, con revisión de cambios por el equipo.
- **Applitools Eyes**: usa lo que denomina «IA visual» para comparar como lo haría una persona e ignorar diferencias irrelevantes de renderizado.

**Limitación clave:** detectan **cambios**, no **calidad**. Necesitan una versión de referencia que se da por correcta. Si la referencia ya tiene diez variantes de botón, la herramienta no lo señala. Son útiles para no empeorar, pero no para diagnosticar el estado de una interfaz.

## Fuentes

- [BackstopJS](https://github.com/garris/BackstopJS) — enlace comprobado 2026-12-15
- [Playwright. Visual comparisons](https://playwright.dev/docs/test-snapshots) — enlace comprobado 2026-12-15
- [Chromatic](https://www.chromatic.com/) — enlace comprobado 2026-12-15 · [Percy](https://percy.io/) — enlace comprobado 2026-12-15 · [Applitools](https://applitools.com/) — enlace comprobado 2026-12-15
