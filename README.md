# Azure SQL telemetry | Demo en directo

### De la carga al diagnóstico: observa lo que ocurre dentro de tu base de datos.

[![Ver la web](https://img.shields.io/badge/VER_LA_WEB-GitHub_Pages-38bdf8?style=for-the-badge)](https://jorgeperona.github.io/AzureDbWatcher-Demo/)
[![Laboratorio SQL](https://img.shields.io/badge/LABORATORIO-T--SQL-6366f1?style=for-the-badge)](sql/README.md)
[![Carga con Elastic Jobs](https://img.shields.io/badge/CARGA-Elastic_Jobs-f59e0b?style=for-the-badge)](sql/elastic-jobs/README.md)

Material para una sesión práctica de telemetría de Azure SQL: **Elastic Job Agent** ejecuta cargas sobre las dos bases de datos para generar contención y analizar las señales en **Azure Data Explorer (ADX)**. La arquitectura utiliza **Azure Event Hubs** como intermediario para transportar las métricas de Azure Monitor. Los planes de **JMeter** siguen disponibles como alternativa opcional.

> **Solo en laboratorio.** Los scripts modifican datos y pueden provocar bloqueos, consumo de recursos y costes. Los scripts de creación de tablas eliminan los datos de las tablas de demostración existentes. Nunca ejecutes estas pruebas en producción.

## El recorrido de la sesión

```text
PREPARAR                  GENERAR CARGA           OBSERVAR              EXPLICAR
Tablas + SPs    -->    Elastic Job Agent    -->    Métricas + esperas --> Causa y efecto
```

| Escenario | Qué provocamos | Qué observar |
|---|---|---|
| **Bloqueo prolongado** | Una transacción retiene una fila mientras otra intenta actualizarla | Sesiones bloqueadas, esperas `LCK_M_*` y timeout |
| **Deadlocks** | Varias conexiones actualizan filas en distinto orden | Eventos o gráficos de deadlock; no solo mensajes |
| **Carga de tabla** | Actualizaciones con `TABLOCKX`, cálculos y lecturas | Contención y evolución de CPU y E/S |
| **Carga opcional con JMeter** | Usuarios concurrentes contra Azure SQL | Errores, tiempos de respuesta y métricas de la base de datos |

Los deadlocks no están garantizados en cada ejecución y la carga no garantiza saturación. Correlaciona las sesiones y las horas con la monitorización.

## Empieza por aquí

### Topología del laboratorio

El entorno de la sesión utiliza **dos servidores lógicos de Azure SQL**, `SQLServer01` y `SQLServer02`, con **una base de datos en cada servidor**, ambas con los datos de ejemplo **AdventureWorksLT**.

| Servidor lógico | Base de datos | Datos de ejemplo |
|---|---|---|
| `SQLServer01` | Una base de datos de laboratorio | AdventureWorksLT |
| `SQLServer02` | Una base de datos de laboratorio | AdventureWorksLT |

El [código Bicep](infra/README.md) despliega el servidor de control, la base de jobs, la identidad y Elastic Job Agent; las dos bases de carga deben existir previamente. Los [scripts SQL](sql/elastic-jobs/README.md) configuran los permisos y los jobs para ejecutar dos sesiones de deadlocks y una de CPU/E/S en cada base. El coordinador puede programarse cada dos horas. Los jobs se crean **deshabilitados**: requieren validación y activación explícita. El bloqueo prolongado del ejemplo siguiente se ejecuta manualmente.

La arquitectura prevista exporta las métricas de cada base de datos a través de Azure Monitor y Event Hubs para su ingesta y análisis en ADX:

```text
Azure SQL Database → Diagnostic settings → Event Hubs → Azure Data Explorer
```

Sigue la [guía de configuración de telemetría con Event Hubs y ADX](docs/telemetria-azure-sql-event-hubs-adx.md) para crear el Event Hub, configurar el envío y validar la ingesta. La guía cubre una base de datos individual; repite la configuración de diagnóstico para la segunda. El repositorio no despliega los recursos ni configura la canalización. ADX almacena telemetría, no las bases de datos AdventureWorksLT.

La configuración inicial exporta métricas; no incluye por sí sola el detalle de consultas, esperas, bloqueos ni gráficos de deadlock. Algunas guías y diagramas existentes describen una arquitectura anterior y deben adaptarse al esquema de la nueva telemetría.

**`SalesLT` es un esquema dentro de cada base de datos**, no un servidor ni una base de datos. Por ejemplo, `SalesLT.Customer` identifica la tabla `Customer` del esquema `SalesLT`. AdventureWorksLT ya incluye este esquema y las tablas de ejemplo usadas por JMeter; los scripts SQL del repositorio añaden tablas y procedimientos de estrés al mismo esquema.

Configura los destinos de los jobs y, si usas JMeter, sus planes con los endpoints y nombres de base de datos reales. Para provocar bloqueos o deadlocks entre sesiones, todas las conexiones del escenario deben apuntar a **la misma base de datos del mismo servidor**; las sesiones de `SQLServer01` no bloquean las de `SQLServer02`.

### 1. Prepara el entorno

- Prepara la topología anterior con bases de datos de pruebas aisladas y datos de ejemplo AdventureWorksLT, con permisos para crear tablas y procedimientos.
- Abre SSMS o VS Code con la extensión MSSQL y prepara **varias conexiones independientes**.
- Configura manualmente Event Hubs, Diagnostic settings y ADX siguiendo la [guía de telemetría](docs/telemetria-azure-sql-event-hubs-adx.md); comprueba la conectividad, los permisos y la ingesta antes de generar carga.
- Para la alternativa JMeter, sigue sus [requisitos específicos](loadtesting/README.md); las tablas del laboratorio de estrés no sustituyen a las tablas AdventureWorks que consultan esos planes.

### 2. Instala el laboratorio

Confirma cada base de datos de destino y crea el esquema `SalesLT` si no existe, siguiendo la [guía del laboratorio](sql/README.md). Después ejecuta en **ambas bases**, en este orden:

1. [Crear las cuatro tablas de demostración](sql/CreateTable/Create_All_DemoTables.sql).
2. [Crear los cinco procedimientos de estrés](sql/StoredProcedure/Create_All_StoredProcedures.sql).
3. Despliega la [infraestructura de Elastic Job Agent](infra/README.md), configura conectividad y permisos e instala los [jobs de estrés](sql/elastic-jobs/README.md). Valida primero una ejecución reducida y activa únicamente el coordinador cuando estés preparado.

### 3. Prueba tu primer bloqueo

En la **conexión A**:

```sql
EXEC SalesLT.GenerateLongBlock @Id = 1, @HoldSeconds = 30;
```

En la **conexión B**, mientras A mantiene el bloqueo:

```sql
EXEC SalesLT.TryAccessBlockedRow @Id = 1;
```

Observa el timeout de B y las esperas desde una tercera conexión. Cuando termine A, repite B para comparar. **Un timeout no es un deadlock.**

### 4. Observa, detén y restablece

Registra una línea base antes de generar carga. Empieza con pocas iteraciones y un escenario cada vez. Para detener la carga recurrente, sigue la [guía de Elastic Jobs](sql/elastic-jobs/README.md) y comprueba los workers activos; después verifica las transacciones y sigue la [guía de parada y restablecimiento](sql/README.md#5-detener-y-restablecer).

## Tu mapa del repositorio

| Material | Contenido |
|---|---|
| [Laboratorio SQL](sql/README.md) | Preparación, escenarios, observación y limpieza |
| [Telemetría con Event Hubs y ADX](docs/telemetria-azure-sql-event-hubs-adx.md) | Configuración manual, permisos y validación de la ingesta |
| [Infraestructura de Elastic Job Agent](infra/README.md) | Despliegue Bicep del agente y sus recursos de control |
| [Carga con Elastic Jobs](sql/elastic-jobs/README.md) | Configuración SQL, validación, programación y parada en ambas bases |
| [Azure SRE Agent](sre-agent/README.md) | Configuración local, baseline de ADX e instrucciones de análisis de anomalías |
| [Tablas](sql/CreateTable/README.md) | Datos iniciales y restablecimiento |
| [Procedimientos](sql/StoredProcedure/README.md) | Parámetros, comportamiento y limitaciones |
| [Ejecución y diagnóstico](sql/exec/README.md) | Conexiones concurrentes, consultas y precauciones |
| [Azure Load Testing + JMeter](loadtesting/README.md) | Alternativa opcional: planes, autenticación, JDBC y carga gradual |

**Importante para la demo:** el ejecutor global ejecuta los procedimientos en secuencia; no crea concurrencia. Los mensajes de los generadores no bastan para confirmar un deadlock. Revisa las advertencias de las guías antes del evento.

## Autor de la sesión

**[Jorge Perona Puro](https://sessionize.com/jorgeperona/)** · Microsoft MVP · Microsoft MCT · Azure Cloud Architect en Plain Concepts.

Con 25 años de experiencia en el ecosistema Microsoft, comparte conocimientos sobre Azure e infraestructura cloud con la comunidad hispanohablante. Consulta sus sesiones en [Sessionize](https://sessionize.com/jorgeperona/) y sus artículos en [su blog](https://www.jorgeperona.com/).

## Para seguir explorando

- [Introducción a Azure Event Hubs](https://learn.microsoft.com/azure/event-hubs/event-hubs-about)
- [Documentación de Azure Load Testing](https://learn.microsoft.com/azure/app-testing/load-testing/overview-what-is-azure-load-testing)

**Prepara → provoca → observa → explica.** Y deja el entorno limpio al terminar.
