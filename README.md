# Fabric Database Hub · Laboratorio

[Ver la página del laboratorio en GitHub Pages](https://jorgeperona.github.io/fabric-database-hub/)

Este repositorio es el punto de partida para adaptar el laboratorio de Azure SQL Database watcher a **Fabric Database Hub**. El objetivo es explorar el inventario de bases de datos y la información de rendimiento disponible desde el hub, mientras se relaciona la actividad de una base de datos de pruebas con lo que muestra la experiencia de monitorización.

> **Cambio de enfoque:** Azure SQL Database watcher ya no es la tecnología objetivo de este laboratorio. Fabric Database Hub no debe tratarse como una migración directa del watcher: las funciones, requisitos y recursos compatibles son distintos. Consulta siempre la documentación oficial actual antes de preparar el entorno.

## Antes de empezar

- Lee [Fabric Database Hub](https://learn.microsoft.com/es-es/fabric/database/hub/overview) y la guía oficial para [supervisar bases de datos SQL](https://learn.microsoft.com/es-es/fabric/database/hub/monitor-sql).
- Comprueba en la documentación qué tipos de base de datos aparecen en el inventario y cuáles tienen datos de rendimiento disponibles. La disponibilidad puede variar según el recurso y el estado de la versión preliminar.
- Usa únicamente una base de datos aislada para pruebas. Las cargas y transacciones de laboratorio pueden causar bloqueos, degradar el rendimiento y generar costes; no las ejecutes en producción.
- No asumas que los pasos, permisos, almacenes de telemetría o dashboards de Azure SQL Database watcher se trasladan a Fabric Database Hub.

## Recorrido previsto

1. Revisa los requisitos de acceso y habilitación del hub en tu tenant de Fabric.
2. Añade o localiza un recurso SQL compatible y verifica qué datos de monitorización están disponibles.
3. Genera actividad controlada en una base de datos no productiva cuando los materiales del laboratorio estén disponibles.
4. Correlaciona el intervalo de actividad con la información que presenta Database Hub y consulta la documentación oficial para interpretar sus límites.

Este repositorio aún no incluye los scripts SQL ni los planes de carga del laboratorio. La documentación y la página de GitHub Pages se irán actualizando a medida que se adapten esos materiales.

## GitHub Pages

La página de inicio está en [`docs/index.html`](docs/index.html) y se publica mediante [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

La página pública está en [jorgeperona.github.io/fabric-database-hub](https://jorgeperona.github.io/fabric-database-hub/). Para que esté disponible, activa GitHub Pages en **Settings → Pages → Build and deployment** seleccionando **GitHub Actions** y ejecuta el workflow. Después, el workflow publica únicamente el contenido de `docs/` cuando hay cambios en `main`; también se puede ejecutar manualmente desde **Actions**.

Para previsualizar la página localmente:

```bash
python -m http.server 8000 --directory docs
```

Abre <http://localhost:8000>.
