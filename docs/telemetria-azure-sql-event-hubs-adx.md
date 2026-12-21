# Envío de telemetría de Azure SQL Database a Azure Data Explorer

## 1. Objetivo y alcance

Configurar, desde el portal de Azure, la exportación de métricas de rendimiento de **una base de datos individual de Azure SQL Database** a una base de datos existente de **Azure Data Explorer (ADX)**:

```text
Azure SQL Database → Diagnostic settings → Event Hubs → Azure Data Explorer
```

La solución utiliza Azure Monitor como origen de las métricas y no depende de Azure SQL Database watcher. La configuración de este documento es manual: el repositorio no despliega estos recursos ni configura la canalización. Para monitorizar otra base de datos, repite la configuración de diagnóstico en ella.

> **Alcance de las señales:** la configuración inicial exporta métricas, no el detalle de consultas, esperas, bloqueos ni gráficos de deadlock que proporcionaba Database watcher. Algunas categorías de logs pueden habilitarse por separado. Su disponibilidad y contenido no implican equivalencia con watcher.

## 2. Requisitos

- Una Azure SQL Database individual y un clúster ADX operativo, con una base de datos de destino, por ejemplo `SqlMonitoring`. Son bases de datos distintas: ADX almacena la telemetría, no los datos de la base SQL.
- Un Event Hubs namespace en la **misma región que la base de datos SQL**. Preferiblemente, sitúa también ADX en esa región. Los nombres de namespace deben ser únicos.
- Permisos para crear recursos Event Hubs, configurar los diagnósticos de la base SQL y consultar los recursos de destino. Quien configure el diagnóstico necesita el permiso `ListKey` sobre la regla de autorización del namespace.
- Permisos para habilitar la identidad del clúster, asignarle roles de Azure y crear la conexión de datos. En ADX, se necesitan permisos para crear tablas y mappings; modificar la política de identidad administrada requiere **AllDatabasesAdmin**.
- La configuración genera costes de Event Hubs y ADX, además de los posibles costes de red y otras categorías de telemetría. Úsala inicialmente en un entorno de laboratorio.

## 3. Crear Azure Event Hubs

### 3.1. Namespace

1. En [Azure Portal](https://portal.azure.com), busca **Event Hubs** y selecciona **Create**.
2. Configura los siguientes valores de ejemplo y crea el namespace:

   | Parámetro | Valor |
   |---|---|
   | Subscription | Suscripción del laboratorio |
   | Resource group | Grupo de recursos de monitorización |
   | Namespace name | Un nombre único, por ejemplo `evh-sql-monitoring-<sufijo>` |
   | Location | Región de la base de datos SQL |
   | Pricing tier | Basic |
   | Throughput units | 1, como punto de partida |

Basic es una opción inicial para una carga reducida, no una garantía de capacidad. Mide el tráfico y ajusta la capacidad según los resultados. Basic admite un solo grupo de consumidores, un día de retención como máximo y no admite Private Link ni firewall IP. Para más grupos, mayor retención o conectividad privada, valora Standard u otra modalidad compatible.

### 3.2. Event Hub y seguridad

1. Dentro del namespace, abre **Event Hubs → + Event Hub**.
2. Crea `sql-metrics` con **2 particiones** y **1 día** de retención. Utiliza el grupo de consumidores existente `$Default`.
3. Reserva `$Default` exclusivamente para esta conexión de ADX. No lo compartas con otros consumidores ni con otra conexión de datos. Si necesitas consumidores adicionales, utiliza un nivel que admita grupos adicionales y dedica uno a cada conexión.
4. En el namespace, abre **Shared access policies → + Add** y crea `sql-diagnostics-policy` con permisos **Manage**, **Send** y **Listen**. Azure Monitor requiere los tres permisos para el destino Event Hubs; no publiques ni copies las claves.
5. Comprueba la conectividad pública y la autenticación del namespace. Basic no permite Private Link ni firewall IP; no presupongas que este diseño satisface requisitos de red privada. En un nivel con firewall, consulta los requisitos de acceso de servicios Microsoft de confianza y la conectividad desde ADX.

## 4. Configurar Diagnostic settings en la base SQL

1. En el portal, abre la **base de datos SQL individual**, no solo el servidor lógico.
2. En **Monitoring → Diagnostic settings**, selecciona **Add diagnostic setting** y asígnale el nombre `diag-sql-to-adx`.
3. En **Metrics**, selecciona **Basic**. Según el portal, revisa las categorías disponibles y activa opcionalmente **InstanceAndAppAdvanced** para las métricas adicionales que necesites.
4. Deja inicialmente sin seleccionar los logs **QueryStoreRuntimeStatistics**, **QueryStoreWaitStatistics**, **Deadlocks**, **Blocks** y **Errors**. Actívalos después solo si necesitas esas señales y has validado el esquema y el coste. Una métrica de recuento de deadlocks no sustituye al detalle de un evento.
5. En **Destination details**, selecciona **Stream to an event hub**, la suscripción correspondiente, el namespace creado, `sql-metrics` y la política `sql-diagnostics-policy`.
6. Guarda la configuración.

Las métricas disponibles dependen del nivel y las características de la base SQL. Las métricas con dimensiones se exportan agregadas mediante Diagnostic settings, y no todas las métricas admiten exportación. Consulta la columna **DS Export** de la [lista de métricas de SQL Database](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-sql-servers-databases-metrics).

### Verificar la recepción

En **Metrics** del namespace o del Event Hub, según la vista disponible, consulta **Incoming Messages**, **Incoming Bytes** y **Throttled Requests**, filtrando por Event Hub cuando corresponda. Espera a que lleguen datos y confirma que aumentan los mensajes antes de continuar. Una cifra agregada del namespace, por sí sola, no demuestra que los mensajes procedan de la base SQL.

## 5. Preparar Azure Data Explorer

### 5.1. Identidad y permisos

1. En el clúster ADX, abre **Identity**, habilita **System assigned** y guarda.
2. En **Access control (IAM)** del Event Hub `sql-metrics` —o del namespace si corresponde—, asigna a esa identidad el rol **Azure Event Hubs Data Receiver**. Espera la propagación del permiso.
3. Comprueba que la política de identidad administrada del clúster o de la base `SqlMonitoring` permite el uso **DataConnection** para esa identidad. Si no está permitido, un administrador con **AllDatabasesAdmin** puede ejecutar en ADX:

   ```kusto
   .alter-merge database SqlMonitoring policy managed_identity '[{"ObjectId":"system","AllowedUsages":"DataConnection"}]'
   ```

   Este comando añade el uso sin sustituir los demás usos existentes. `system` identifica la identidad asignada al sistema del clúster. La concesión RBAC y la política ADX son controles distintos: ambos deben permitir el acceso.

### 5.2. Crear tabla y mapping para conservar el evento

En la interfaz de consultas de ADX, selecciona `SqlMonitoring` y ejecuta estos comandos **una vez**, por separado:

```kusto
.create table SqlDiagnosticRaw (Event:dynamic)
```

```kusto
.create table SqlDiagnosticRaw ingestion json mapping 'SqlDiagnosticRawMapping' '[{"column":"Event","Properties":{"Path":"$"}}]'
```

El mapping conserva el documento JSON completo en `Event`, incluido el array `records` cuando está presente; no lo normaliza ni configura una política de actualización. No establezcas retención cero para esta tabla si necesitas consultar los eventos originales. Si la tabla o el mapping ya existen, revisa su esquema y política de retención antes de reutilizarlos; no los elimines ni sustituyas automáticamente.

### 5.3. Crear la conexión de datos

Para seleccionar explícitamente la identidad administrada y el mapping existente:

1. En el portal, abre el clúster ADX → **Databases → SqlMonitoring → Data ingestion → Add data connection**.
2. Selecciona **Event Hubs** y configura:

   | Parámetro | Valor |
   |---|---|
   | Data connection name | `adx-sql-metrics` |
   | Event Hubs namespace | El namespace creado |
   | Event Hub | `sql-metrics` |
   | Consumer group | `$Default`, reservado a esta conexión |
   | Managed identity | **System-assigned** |
   | Target table | `SqlDiagnosticRaw` |
   | Data format | `JSON` |
   | Column mapping | `SqlDiagnosticRawMapping` |
   | Compression | `None` |

3. Crea la conexión y comprueba su estado. Confirma la asignación del rol, la política de identidad y la identidad seleccionada: si no se selecciona una identidad, la conexión puede utilizar autenticación basada en claves.
4. Por defecto, la conexión lee eventos encolados **después de su creación**. Si necesitas recuperar eventos anteriores, configura una fecha de inicio de recuperación al crearla, si está disponible; solo pueden recuperarse los eventos que aún estén dentro de la retención del Event Hub.

La tabla, el formato y el mapping son valores predeterminados de la conexión; no hace falta implementar enrutamiento dinámico para este escenario. Algunas propiedades de ingestión incluidas en un evento podrían sobrescribir esos valores.

Como alternativa, **Get data → Event Hubs** permite crear una tabla y un mapping a partir de una muestra. Para conservar el evento completo, revisa el mapping generado antes de utilizar las consultas siguientes. El asistente requiere ingesta de streaming configurada y no admite crear conexiones a Event Hubs mediante private endpoints; consulta la [documentación del asistente](https://learn.microsoft.com/azure/data-explorer/create-event-hubs-connection).

## 6. Verificar los datos

Tras esperar la llegada y la ingesta de nuevos eventos, consulta la tabla:

```kusto
SqlDiagnosticRaw
| count
```

```kusto
SqlDiagnosticRaw
| take 10
```

Si los eventos tienen el formato de métricas de Azure Monitor con un array `records`, esta consulta muestra las métricas y sus recursos de origen:

```kusto
SqlDiagnosticRaw
| mv-expand record = Event.records
| extend Timestamp = todatetime(record.time),
         ResourceId = tostring(record.resourceId),
         MetricName = tostring(record.metricName),
         Average = todouble(record.average)
| where Timestamp > ago(24h)
| project Timestamp, ResourceId, MetricName, Average
| order by Timestamp desc
| take 100
```

Comprueba que `ResourceId` identifica la base SQL configurada y revisa los nombres de métricas reales. Compara, por ejemplo, la CPU con Azure Monitor usando la misma métrica, intervalo temporal y agregación. Si `records` o sus campos no aparecen, inspecciona el JSON de `Event` y adapta la consulta al esquema recibido; no interpretes valores vacíos como telemetría correcta.

## 7. Validación y diagnóstico

| Comprobación | Si falla |
|---|---|
| Llegan mensajes al Event Hub correcto | Revisa la región, el Diagnostic setting, la política SAS y sus permisos. |
| ADX lee nuevos eventos | Revisa el grupo de consumidores exclusivo, la conexión, la identidad, el rol Data Receiver y la política `DataConnection`. |
| Hay filas en `SqlDiagnosticRaw` | Revisa errores y latencia de ingesta, formato JSON, tabla y mapping. No confundas recepción en Event Hubs con ingesta correcta en ADX. |
| `Event.records` y `ResourceId` contienen datos | Inspecciona la carga real y verifica que el mapping usa `Path: "$"`; comprueba que la telemetría es de la base esperada. |
| La retención cubre interrupciones | Basic conserva hasta un día: dimensiona la recuperación y usa un nivel adecuado si necesitas más tiempo. |
| No hay limitaciones ni costes inesperados | Revisa throttling, capacidad, latencia, fallos de ingesta y retención en ADX. |

Para añadir una segunda base, crea en ella otra configuración de diagnóstico apuntando al mismo Event Hub y verifica ambos `ResourceId` en ADX. Cada base regional debe estar en la misma región que su Event Hub.

## 8. Referencias oficiales

- [Diagnostic settings en Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/data-collection/diagnostic-settings)
- [Exportar telemetría de Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/metrics-diagnostic-telemetry-logging-streaming-export-configure)
- [Comparación de niveles de Event Hubs](https://learn.microsoft.com/azure/event-hubs/compare-tiers)
- [Crear una conexión Event Hubs en ADX](https://learn.microsoft.com/azure/data-explorer/create-event-hubs-connection)
- [Ingesta desde Event Hubs e identidades administradas](https://learn.microsoft.com/azure/data-explorer/ingest-data-event-hub-overview)
- [Tutorial de ingesta de métricas y logs de Azure Monitor en ADX](https://learn.microsoft.com/azure/data-explorer/ingest-data-no-code)
