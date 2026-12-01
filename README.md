# Data Mart San Fernando: morosidad estudiantil con SQL Server, SSIS y Power BI

Solución de Inteligencia de Negocios para medir, explicar y gestionar la **morosidad estudiantil** del **Instituto Superior San Fernando** (Piura, Perú). El proyecto integra la información académica y financiera del instituto en un Data Mart en SQL Server, la transforma con un paquete ETL en SQL Server Integration Services (SSIS) y la presenta en un dashboard interactivo de Power BI.

> Proyecto final del curso **Inteligencia de Negocios** · Universidad Tecnológica del Perú (UTP) · 2026

![Arquitectura de Inteligencia de Negocios](documentacion/imagenes/01_arquitectura_bi.png)

## Resumen

El instituto registra estudiantes, matrículas, rubros de cobro, costos personalizados y pagos en su plataforma académica y financiera, pero no contaba con una herramienta analítica que consolidara y conciliara esa información. El Data Mart calcula para cada obligación el **importe exigible real** (costo personalizado o, en su defecto, el costo general del rubro), el total pagado y el saldo, y distingue la deuda pendiente de la deuda vencida con una fecha de corte fija (**15/11/2026**).

| Indicador (corte 15/11/2026) | Resultado |
|---|---|
| Estudiantes | 1 010 |
| Matrículas (2026-I y 2026-II) | 1 438 |
| Obligaciones académicas | 8 628 |
| Importe exigible | S/ 1 406 397 |
| Saldo pendiente | S/ 575 690 |
| Saldo vencido | S/ 523 240 |
| Tasa de morosidad económica | 38,7 % |
| Deuda vencida mayor a 90 días | 73,4 % |
| Estudiantes con saldo vencido | 575 |
| Variación de recaudación 2026-II vs 2026-I | −17,3 % |

*Fuente: Data Mart SAN_FERNANDO_MD y dashboard SAN_FERNANDO.pbix, según el informe final del proyecto.*

## Arquitectura

```text
Excel origen (OrigenDatamart / BASE_ORIGEN.xlsx)
        │  SSIS · tareas 01–10 (extracción)
        ▼
SAN_FERNANDO_DB   ── capa cruda: réplica fiel de la fuente
        │  SSIS · tarea 11 (carga ODS)
        ▼
SAN_FERNANDO_ODS  ── capa relacional depurada (PK / FK)
        │  SSIS · tareas 12–16 (dimensiones, hechos, conciliación, integridad)
        ▼
SAN_FERNANDO_MD   ── Data Mart dimensional (constelación de hechos)
        │  modo Importar
        ▼
Power BI Desktop  ── dashboard SAN_FERNANDO.pbix (5 páginas)
```

| Capa | Herramienta | Responsabilidad |
|---|---|---|
| Fuente | Microsoft Excel | Libro exportado de la plataforma institucional con catálogos, estudiantes, rubros, matrículas, pagos y costos personalizados |
| ETL | SSIS (Visual Studio) | Paquete de dieciséis tareas: extracción, carga del ODS, dimensiones, hechos, conciliación y validación |
| Almacenamiento | SQL Server Express LocalDB | Tres bases: cruda, relacional y dimensional |
| Administración | SQL Server Management Studio 22 | Consultas de control y validación de cifras |
| Visualización | Power BI Desktop | Modelo semántico, medidas DAX y dashboard interactivo |

## Bases de datos

### 1. Base de datos cruda · `SAN_FERNANDO_DB`

Replica fielmente las tablas de la fuente operativa (estudiantes, matrículas, pagos de estudiantes, rubros, carreras, ciclos, semestres, modalidades, turnos y costos personalizados). Se cargan sin relaciones ni transformaciones, y sirven como punto de partida auditable del ETL.

![Base de datos cruda SAN_FERNANDO_DB](documentacion/imagenes/02_bd_cruda_SAN_FERNANDO_DB.png)

### 2. Base de datos relacional · `SAN_FERNANDO_ODS`

Los datos ya están depurados e integrados mediante claves primarias y foráneas. Las matrículas se relacionan con estudiantes, carreras, ciclos, semestres, modalidades y turnos; los pagos con estudiantes y rubros; y los costos personalizados asocian a cada estudiante con el rubro al que se aplica la beca o el descuento.

![Base de datos relacional SAN_FERNANDO_ODS](documentacion/imagenes/03_bd_relacional_SAN_FERNANDO_ODS.png)

### 3. Base de datos dimensional · `SAN_FERNANDO_MD`

Esquema de **constelación de hechos**: dos tablas de hechos comparten seis dimensiones conformadas. Todas las relaciones son de uno a muchos y están implementadas como restricciones FOREIGN KEY. `DimFecha` cumple un rol doble (fecha de vencimiento y fecha de pago).

![Base de datos dimensional SAN_FERNANDO_MD](documentacion/imagenes/04_bd_dimensional_SAN_FERNANDO_MD.png)

| Tabla | Tipo | Granularidad / contenido | Registros |
|---|---|---|---|
| `FactObligaciones` | Hecho | Una fila por matrícula y rubro: costo general, costo personalizado, importe exigible, total pagado, saldo pendiente, excedente | 8 628 |
| `FactPagos` | Hecho | Una fila por pago registrado: monto pagado, descuento, cantidad de pagos | 4 669 |
| `DimEstudiante` | Dimensión | DNI, nombres, género, fecha de nacimiento, ubicación | 1 010 |
| `DimCarrera` | Dimensión | Programa de estudio | 3 |
| `DimCiclo` | Dimensión | Ciclos I a VI | 6 |
| `DimSemestre` | Dimensión | Nombre, fecha de inicio y fin | 14 |
| `DimRubro` | Dimensión | Concepto, costo general, carrera, ciclo, semestre, vencimiento | 1 347 |
| `DimFecha` | Dimensión | FechaKey (aaaammdd), año, mes, día | 305 |

## Proceso ETL en SSIS

El paquete `Package.dtsx` ejecuta dieciséis tareas en secuencia:

| Tareas | Etapa | Descripción |
|---|---|---|
| 01 – 10 | Extracción | Importación desde el Excel origen hacia `SAN_FERNANDO_DB`: carreras, ciclos, modalidades, semestres, turnos, estudiantes, rubros, matrículas, pagos y costos personalizados |
| 11 | Carga del ODS | Traslado a `SAN_FERNANDO_ODS` con tipos normalizados, depuración de claves y respaldo de registros observados |
| 12 | Dimensiones | Construcción de las seis dimensiones con claves sustitutas |
| 13 | FactPagos | Carga de los pagos válidos |
| 14 | FactObligaciones | Una obligación por cada matrícula y rubro aplicable, con su importe exigible |
| 15 | Conciliación | Aplicación de pagos a obligaciones: total pagado, saldo, excedente y estado |
| 16 | Integridad | Controles de conteos, importes y claves huérfanas |

![Ejecución del paquete ETL en SSIS](documentacion/imagenes/06_etl_ssis_ejecucion.png)

**Reglas de transformación principales**

- `ImporteExigible = COALESCE(CostoPersonalizado, CostoGeneral)`
- `SaldoPendiente = máx(ImporteExigible − TotalPagado; 0)`; el exceso se registra como excedente en la misma obligación.
- Saldo vencido: suma de saldos positivos con vencimiento anterior al 15/11/2026.
- Cada pago se asocia a una sola obligación por estudiante y rubro; el resultado queda en `EstadoConciliacion` (PENDIENTE, CONCILIADO u OBSERVADO).

**Calidad de datos:** 5 457 registros de pagos en la capa cruda se transformaron en 4 669 pagos válidos, de los cuales 4 613 se aplicaron a obligaciones, con una tasa de conciliación de 98,8 % de los pagos elegibles.

## Dashboard en Power BI

El archivo `powerbi/SAN_FERNANDO.pbix` se conecta en modo Importar a `SAN_FERNANDO_MD`. Todas las páginas incluyen segmentadores de **Semestre** y **Carrera**, tarjetas de KPI y filtrado cruzado.

### Pantalla principal: Resumen ejecutivo financiero

![Dashboard · Resumen ejecutivo financiero](documentacion/imagenes/07_dashboard_resumen_ejecutivo.png)

| Página | Contenido |
|---|---|
| Resumen ejecutivo financiero | Matrículas, obligaciones, importe exigible, pagos aplicados, saldo pendiente y tasa de morosidad; saldos por semestre y recaudación mensual |
| Morosidad académica | Estudiantes y obligaciones vencidas, desagregación por carrera, ciclo, semestre y antigüedad, y tabla de detalle para Finanzas |
| Recaudación académica | Recaudación registrada frente a pagos aplicados e importe exigible, tendencia mensual, por carrera y concepto |
| Comparativo 2026-I vs 2026-II | Variaciones de matrículas, recaudación y saldo vencido entre semestres |
| Perfil del estudiante | Segmentación agregada por edad, género, departamento y distrito |

<details>
<summary>Ver más capturas del dashboard</summary>

![Morosidad académica](documentacion/imagenes/08_dashboard_morosidad.png)

![Recaudación académica](documentacion/imagenes/09_dashboard_recaudacion.png)

![Comparativo 2026-I vs 2026-II](documentacion/imagenes/10_dashboard_comparativo.png)

</details>

## Planeamiento estratégico

| Archivo | Contenido |
|---|---|
| `excel/01_Diagnostico_Estrategico_San_Fernando_Actualizado.xlsx` | Análisis PESTEL, competitividad (Porter), matrices EFE, EFI y MPC, resumen del diagnóstico y fuentes |
| `excel/02_BSC_Planeamiento_Estrategico_San_Fernando_Actualizado.xlsx` | OCP, cuadro del BSC, mapa estratégico, áreas responsables, matrices estratégicas, indicadores y panel ejecutivo |

Los KPI del Data Mart alimentan el **Balanced Scorecard 2027**; por ejemplo, la meta OCP1.1 reduce la tasa de morosidad un 10 % relativo (de 38,7 % a 34,8 %).

## Estructura del repositorio

```text
sanfernando-datamart-bi/
├── datos_origen/
│   └── OrigenDatamart_SanFernando_20261113.xlsx   # Excel origen cargado a la capa cruda
├── sql/
│   ├── 01_base_db_cruda.sql                       # Script de SAN_FERNANDO_DB (estructura + datos)
│   ├── 02_base_ods_relacional.sql                 # Script de SAN_FERNANDO_ODS (estructura + datos)
│   └── 03_base_dm_dimensional.sql                 # Script de SAN_FERNANDO_MD (estructura + datos)
├── etl/
│   ├── ETL_SanFernando_ODS.slnx                   # Solución de Visual Studio
│   └── ETL_SanFernando_ODS/                       # Proyecto SSIS (Package.dtsx, .dtproj, conexiones)
├── powerbi/
│   └── SAN_FERNANDO.pbix                          # Dashboard de Power BI
├── excel/                                         # Diagnóstico estratégico y Balanced Scorecard
└── documentacion/
    ├── Informe_Final_San_Fernando.docx            # Informe final del proyecto
    ├── Informe_Sustentacion.docx                  # Informe de sustentación
    ├── Manual_Usuario.docx                        # Manual de usuario (Power BI y SSMS 22)
    └── imagenes/                                  # Capturas extraídas del informe final
```

## Cómo reproducir el proyecto

**Requisitos:** Windows, SQL Server Express LocalDB (`(localdb)\MSSQLLocalDB`), SQL Server Management Studio, Visual Studio con la extensión SQL Server Integration Services, proveedor Microsoft OLE DB Driver para SQL Server (MSOLEDBSQL), Microsoft Access Database Engine (ACE OLE DB 12.0) para leer Excel, y Power BI Desktop.

1. **Restaurar las bases desde los scripts.** Cada script comienza con `USE [<base>]`, así que primero crea las bases vacías en SSMS:

   ```sql
   CREATE DATABASE SAN_FERNANDO_DB;
   CREATE DATABASE SAN_FERNANDO_ODS;
   CREATE DATABASE SAN_FERNANDO_MD;
   ```

   Luego ejecuta en orden `sql/01_base_db_cruda.sql`, `sql/02_base_ods_relacional.sql` y `sql/03_base_dm_dimensional.sql`. Los scripts están en UTF-16 (formato de exportación de SSMS) e incluyen estructura y datos.

2. **(Opcional) Ejecutar el ETL.** El administrador de conexiones de Excel del paquete apunta a `C:\DATA_SAN_FERMANDO\BASE_ORIGEN.xlsx`. Copia `datos_origen/OrigenDatamart_SanFernando_20261113.xlsx` a esa ruta con el nombre `BASE_ORIGEN.xlsx` (o ajusta la conexión), abre `etl/ETL_SanFernando_ODS.slnx` en Visual Studio y ejecuta `Package.dtsx`. Las conexiones a SQL Server usan autenticación integrada de Windows; no se incluyen usuarios ni contraseñas.

3. **Abrir el dashboard.** Abre `powerbi/SAN_FERNANDO.pbix` en Power BI Desktop y, si es necesario, actualiza el origen a tu instancia de `SAN_FERNANDO_MD`. El [manual de usuario](documentacion/Manual_Usuario.docx) detalla la conexión, actualización y navegación.

## Equipo

| Integrante |
|---|
| Alexis Bienvenido Lopez |
| Franco Mario Peña Calle |
| Jeysson David Pacherres Montero |

**Docente:** Balcazar Chumacero, Oscar Eduardo
**Curso:** Inteligencia de Negocios · Universidad Tecnológica del Perú

## Nota sobre los datos

Los datos personales se trataron con criterios de minimización y confidencialidad, en concordancia con la Ley N.° 29733 de Protección de Datos Personales. El Excel origen y los scripts SQL contienen registros de estudiantes; revisa este punto antes de cambiar la visibilidad del repositorio.
