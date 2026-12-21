# Database Explorer · Laboratorio

[Ver la página del laboratorio en GitHub Pages](https://jorgeperona.github.io/fabric-database-hub/)

Este repositorio adapta el laboratorio de Azure SQL Database watcher para enviar telemetría de las bases de datos a **DB Explorer** mediante **Azure Monitor diagnostic settings** y **Azure Event Hubs**. El flujo previsto es:

```text
Bases de datos → Diagnostic settings → Azure Event Hubs → DB Explorer
```

No se utilizará Fabric Data Explorer como destino. Tampoco se usará **Fabric Database Hub**: está en versión preliminar y, para las necesidades de este laboratorio, no muestra toda la información requerida ni permite personalizar la monitorización como se necesita. **Azure SQL Database watcher** tampoco es una opción porque está deprecated. Por eso el laboratorio enviará la telemetría directamente desde las bases de datos a DB Explorer mediante Event Hubs.

La configuración de Event Hubs y la conexión/ingesta en DB Explorer son pasos distintos que deben configurarse para que la telemetría llegue al destino.

## Antes de empezar

- Consulta la documentación de [exportación de telemetría de Azure SQL mediante diagnostic settings](https://learn.microsoft.com/azure/azure-sql/database/metrics-diagnostic-telemetry-logging-streaming-export-configure) y revisa qué categorías están disponibles para cada recurso.
- Configura un Event Hub como destino de los diagnostic settings y prepara DB Explorer para leer o ingerir los eventos desde ese Event Hub.
- Ten en cuenta que diagnostic settings solo exporta las categorías de logs y métricas que el servicio admite; no es una copia completa de la base de datos ni garantiza que toda la información de rendimiento esté disponible.
- Usa únicamente bases de datos no productivas para las pruebas. Las cargas pueden causar bloqueos, degradar el servicio y generar costes.

## Recorrido previsto

1. Identifica las bases de datos y las categorías de telemetría que quieres observar.
2. Crea o selecciona un Event Hub y configura los diagnostic settings de cada recurso para enviar allí las categorías elegidas.
3. Configura la conexión desde DB Explorer al Event Hub y valida que los eventos se reciben e interpretan correctamente.
4. Genera actividad controlada en bases de datos no productivas y correlaciona el intervalo con los datos que aparecen en DB Explorer.

Este repositorio aún no incluye los scripts SQL ni los planes de carga del laboratorio. La documentación y la página de GitHub Pages se irán actualizando conforme se adapten esos materiales al nuevo flujo.

## GitHub Pages

La página de inicio está en [`docs/index.html`](docs/index.html) y se publica mediante [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

La página pública está en [jorgeperona.github.io/fabric-database-hub](https://jorgeperona.github.io/fabric-database-hub/). Para que esté disponible, activa GitHub Pages en **Settings → Pages → Build and deployment** seleccionando **GitHub Actions** y ejecuta el workflow. Después, el workflow publica únicamente el contenido de `docs/` cuando hay cambios en `main`; también se puede ejecutar manualmente desde **Actions**.

Para previsualizar la página localmente:

```bash
python -m http.server 8000 --directory docs
```

Abre <http://localhost:8000>.
