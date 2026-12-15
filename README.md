# 📡 Seguimiento de Operación FTTH: Dashboard de control end-to-end en Power BI

> Tablero de control operativo para el despliegue de redes de fibra óptica (FTTH). Hace el seguimiento de cada proyecto desde la asignación hasta la facturación: permisos, diseño, construcción, calidad, pruebas ONT, materiales y pago a contratistas.

**Autor:** Walter Lobos Cárdenas, Ingeniero Estadístico, MBA
**Contexto:** Desarrollado en INELCOM Chile como herramienta de gestión de la operación de despliegue de fibra óptica.
**Herramientas:** Power BI Desktop · Power Query (M) · DAX · SharePoint / OneDrive · Google Sheets

> ⚠️ **Nota de confidencialidad:** este repositorio documenta la **arquitectura, el modelo y la lógica** del dashboard. No incluye el archivo `.pbix` original ni datos reales de la empresa o sus clientes. Las imágenes son recreaciones con datos ficticios.

---

## 1. El problema de negocio

En un despliegue FTTH, cada proyecto (identificado por un ID) pasa por una cadena larga de etapas, con distintas áreas y empresas contratistas (EE.AA.) involucradas:

```
Asignación → Permisos → Diseño / Ingeniería → Construcción → Certificación
→ Documentación As-Built → Calidad → Pruebas ONT → Liberación (RTS) → Facturación → Pago a contratistas
```

Antes del dashboard, el estado de cada proyecto estaba repartido en planillas Excel, exportaciones CSV del sistema del mandante y formularios de terreno en Google Sheets. Eso hacía difícil responder rápido preguntas como:

- ¿Cuántas **facilidades (hogares)** se van a liberar este mes contra el target RTS?
- ¿Dónde está atascado cada proyecto y qué contratista es responsable?
- ¿Qué proyectos tienen el diseño **atrasado o por vencer**?
- ¿Cuánto se **informó, aprobó y facturó** en mano de obra y qué diferencias hay?
- ¿Cuánto material se entregó, se consumió y se devolvió por contratista?

## 2. La solución

Un único modelo en Power BI que **integra 13 fuentes de datos**, se actualiza desde SharePoint/OneDrive y Google Sheets, y ofrece **62 páginas de análisis** agrupadas por etapa del proceso, con navegación desde un menú central y búsqueda directa por ID de proyecto.

### Cifras del modelo

| Indicador | Valor |
|---|---|
| Páginas del informe | 62 |
| Visuales | 1.108 (530 segmentadores, 308 matrices, 42 tablas, 45 tarjetas, gráficos combinados, mapa) |
| Tablas de negocio | 19 |
| Relaciones | 16 |
| Fuentes de datos | 13 (Excel y CSV en SharePoint/OneDrive y 4 hojas de Google Sheets) |
| Proyectos en la tabla maestra | ~3.000 IDs |
| Líneas de mano de obra / unidades de obra | ~30.000 |
| Columnas en la tabla maestra | 219 |

## 3. Módulos del dashboard

| Módulo | Páginas principales | Qué responde |
|---|---|---|
| **Navegación y visión global** | MENU, Mirada Global, Resumen Semáforo, Áreas de Control | Estado general del portafolio y acceso a cada módulo |
| **Planificación y RTS** | Gráfica RTS, Prioridad Única, Plan Táctico, Comuna Prioritaria, Mirada Ppto VA/NO VA | Facilidades comprometidas contra target RTS por mes, prioridades y presupuesto |
| **Permisos** | Permisos, Permiso Aprobado, Permiso Confirmado, Creación Direcciones | Estado de gestión de permisos, visitas (1ª, 2ª, 3ª), cartas y escalamiento legal, por empresa gestora |
| **Diseño / Ingeniería** | Diseño, Diseño: Plazo Entrega, Diseño: Término, Etiquetas, SPOT | Avance de ingeniería por empresa, fechas de compromiso y semáforo de atraso |
| **Construcción** | Construcción (V1-V3), Estatus Constr., Avance Construcción, Brigada Línea, Tendido Línea, Ejecución CAP, Prechequeo, Liberar HP | Avance de obra, % empalme y % línea, brigadas y vistas por zona/supervisor |
| **Calidad y pruebas** | Calidad (+ gráficas, en proceso), ASB Físicos, Pruebas de ONT, Terreno P ONT, OSP | Revisión de calidad, rechazos, entrega de planos As-Built y estado de pruebas ONT |
| **Facturación** | Fact. ONFS / ONFI / ONFC, RTS Facturación, ONFC vs Pago, Facturación EE.AA., Producción | Mano de obra cubicada vs. informada vs. aprobada, valorización en CLP y pago a contratistas |
| **Materiales y logística** | Consumos, Salida Materiales, Consumos EE.AA., Estimación Materiales | Entregas, consumos y devoluciones de material por contratista y proyecto |

### Vista previa

> Las imágenes recrean dos páginas reales del dashboard (misma distribución, títulos y colores) con **datos ficticios**, para proteger la información de la empresa.

**Gráfica RTS:** facilidades y proyectos contra el target de liberación a ventas, con desglose por fuente, estado de calidad y pruebas ONT.

![Gráfica RTS](img/01_grafica_rts.png)

**Mirada Global:** el estado de cada etapa del proceso en una sola pantalla, con 8 segmentadores y búsqueda por ID.

![Mirada Global](img/02_mirada_global.png)

## 4. Arquitectura de datos

```mermaid
flowchart LR
    subgraph Fuentes
        A1[Excel maestro de control<br/>OneDrive]
        A2[Exportaciones CSV del<br/>sistema del mandante<br/>SharePoint]
        A3[Planilla de Calidad<br/>SharePoint]
        A4[Bases de logística<br/>Excel]
        A5[Formularios de terreno<br/>Google Sheets]
    end
    subgraph PowerQuery[Power Query - ETL]
        B1[Limpieza de moneda y tipos]
        B2[Combinación y anti-join<br/>de bandejas]
        B3[Reglas de negocio<br/>estado pruebas ONT / consumo virtual]
    end
    subgraph Modelo[Modelo tabular]
        C1[(Consolidado_ONF<br/>tabla central por proyecto)]
        C2[(Mano de obra / UO)]
        C3[(Calidad, ONT, permisos)]
        C4[(Logística)]
    end
    D[Informe Power BI<br/>62 páginas]
    A1 & A2 & A3 & A4 & A5 --> B1 --> B2 --> B3 --> C1 & C2 & C3 & C4 --> D
```

Detalle completo en [`docs/modelo-de-datos.md`](docs/modelo-de-datos.md).

## 5. Lógica destacada

Detalle y código en [`docs/logica-dax-powerquery.md`](docs/logica-dax-powerquery.md). Lo principal:

- **Semáforo de atraso de ingeniería (DAX):** clasifica cada proyecto en *Atrasado / Vence hoy / Por vencer / En tiempo* según los días que faltan para la fecha de compromiso.
- **Estado de pruebas ONT (Power Query):** regla de negocio que cruza recursos asignados, recursos con prueba y pruebas terminadas para marcar *Pendiente / Parcial / Terminado / Sin recursos*.
- **Detección de proyectos sin control (Power Query):** une las tres bandejas del sistema del mandante y aplica un *left anti join* contra la tabla maestra para encontrar proyectos que todavía no están en seguimiento.
- **Valorización de mano de obra (DAX):** puntos base × cantidades cubicadas, informadas y aprobadas, diferencias entre etapas y valorización a precio contratista.
- **Consumo virtual de materiales (Power Query):** estima el consumo según el avance del proyecto (aprobado, informado o cubicado).
- **Fecha de actualización:** tabla generada con `DateTime.LocalNow()` y mostrada en cada página.

## 6. Resultados e impacto

<!-- ✏️ Walter: completa con cifras reales que puedas compartir. Ejemplos de lo que conviene poner: -->
- Una sola fuente de verdad para el seguimiento diario de aprox. **3.000 proyectos** FTTH.
- Reducción del tiempo de preparación de reportes de seguimiento: *de [X horas] a [Y minutos]* ✏️
- Visibilidad por contratista para gestionar atrasos de diseño, construcción y calidad.
- Conciliación de mano de obra informada vs. aprobada como apoyo a facturación y pago a EE.AA.
- Usado por *[áreas / cargos]* en reuniones *[diarias / semanales]* ✏️

## 7. Aprendizajes y próximas mejoras

Este tablero creció junto con la operación. Revisándolo con mirada técnica, estas son las mejoras que aplicaría en una versión 2.0:

| Hoy | Mejora propuesta |
|---|---|
| Agregaciones implícitas (Suma / Recuento en cada visual) | Capa de **medidas DAX explícitas** reutilizables (ej. `[Facilidades]`, `[Proyectos]`, `[MO Aprobada CLP]`) |
| *Fecha/hora automática* activada (64 tablas de fecha ocultas) | Desactivarla y usar una **tabla Calendario única** con relaciones inactivas + `USERELATIONSHIP` |
| Tabla maestra ancha (219 columnas) | **Esquema en estrella:** hechos por etapa y dimensiones (Proyecto, Contratista, Central, Fecha) |
| Varias relaciones bidireccionales y 2 muchos-a-muchos | Filtros en una dirección y tablas puente para evitar ambigüedad |
| Columnas calculadas con `TODAY()` | Pasar a medidas para que el atraso se recalcule al consultar y no solo al actualizar |
| 62 páginas, algunas versiones (V2, V3, duplicados) | Consolidar con **marcadores**, *field parameters* y **RLS** por contratista |

## 8. Habilidades demostradas

`Power BI` · `Modelado de datos` · `DAX` · `Power Query (M)` · `ETL multi-fuente` · `SharePoint / OneDrive` · `KPI operacionales` · `Gestión de contratistas` · `Telecomunicaciones / FTTH`

---

📬 **Contacto:** [LinkedIn](https://linkedin.com/in/walterlobosc) · [GitHub](https://github.com/walterlobos1980)
