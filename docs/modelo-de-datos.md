# Modelo de datos

## Tablas

| Tabla | Rol | Origen | Volumen aprox. |
|---|---|---|---|
| `Consolidado_ONF` | **Tabla central**: una fila por proyecto (ID) con 219 columnas de estado y fechas de cada etapa | Excel maestro de control (OneDrive) | ~3.000 proyectos |
| `MA_UO` | Mano de obra y unidades de obra por proyecto: cubicado, informado y aprobado | CSV exportado del sistema del mandante | ~30.000 líneas |
| `MA_UOV2` | Copia enriquecida de `MA_UO` con el avance del proyecto y el cálculo de *consumo virtual* | Derivada en Power Query | ~30.000 líneas |
| `Unidades_de_Obra` | Catálogo de unidades de obra y precios de material | CSV | ~330 |
| `QB`, `QB_D`, `SI` | Bandejas de proyectos del sistema del mandante (datos de terreno, permisos, contactos) | CSV | 400-1.500 c/u |
| `CONSOLIDADO_QB` | Proyectos de las bandejas que **no están** en la tabla maestra (anti-join) | Derivada en Power Query | variable |
| `AC` | Órdenes de ingeniería / acometidas con presupuesto y pago | CSV | ~600 |
| `RESUMEN BITACORA` | Bitácora de revisiones de calidad y observaciones de rechazo | Excel de Calidad (SharePoint) | ~1.000 |
| `Pruebas ONT` | Recursos asignados vs. pruebas ONT realizadas, con estado calculado | Excel | ~2.500 |
| `Base_entrega_Tac`, `DEVOL` | Entregas y devoluciones de material por contratista | Excel de logística | ~1.250 / ~250 |
| `Gestion ONF CL`, `Gestion ONF PONT`, `Gestion ONF Quiebres`, `Drive_Actividad Linea` | Formularios de terreno (asignación de recursos, quiebres, actividad de línea) | Google Sheets publicados como CSV | 20-170 c/u |
| `Calendario` | Dimensión de fecha 2024-2026 (año, mes, semana, trimestre, claves) | DAX `CALENDAR()` | 1.096 días |
| `FechaAct` | Marca de última actualización | Power Query `DateTime.LocalNow()` | 1 |

## Relaciones

```mermaid
flowchart TB
    ONF[(Consolidado_ONF<br/>Nombre = ID proyecto)]
    MAUO[(MA_UO)]
    MAUO2[(MA_UOV2)]
    UO[(Unidades_de_Obra)]
    BIT[(RESUMEN BITACORA)]
    QB[(QB)]
    QBD[(QB_D)]
    SI[(SI)]
    CQB[(CONSOLIDADO_QB)]
    AC[(AC)]
    ONT[(Pruebas ONT)]
    GCL[(Gestion ONF CL)]
    GPONT[(Gestion ONF PONT)]
    TAC[(Base_entrega_Tac)]
    DEV[(DEVOL)]

    MAUO -- "M:1 ↔" --> ONF
    MAUO -- "M:1 →" --> UO
    MAUO -- "1:1 ↔" --> MAUO2
    MAUO2 -. "M:1 inactiva" .-> ONF
    ONF -- "1:1 ↔" --> BIT
    QB -- "1:1 ↔" --> ONF
    QBD -- "1:1 ↔" --> ONF
    SI -- "1:1 ↔" --> ONF
    CQB -- "1:1 ↔" --> ONF
    AC -- "1:1 ↔" --> ONF
    ONT -- "1:1 ↔" --> ONF
    ONF -- "1:1 ↔" --> GCL
    ONT -- "1:1 ↔" --> GPONT
    TAC -- "M:M ↔" --> MAUO
    DEV -- "M:M ↔" --> TAC
    DEV -. "M:M inactiva" .-> MAUO
```

`↔` = filtro bidireccional · `→` = filtro en una dirección · línea punteada = relación inactiva

| Desde | Columna | Hacia | Columna | Cardinalidad | Filtro | Activa |
|---|---|---|---|---|---|---|
| MA_UO | Proyecto mandante | Consolidado_ONF | Nombre | M:1 | Ambos | Sí |
| MA_UO | Related Unidad de Obra | Unidades_de_Obra | CODIGO | M:1 | Único | Sí |
| Base_entrega_Tac | ORDENES | MA_UO | Proyecto mandante | M:M | Ambos | Sí |
| Consolidado_ONF | Nombre | RESUMEN BITACORA | ID | 1:1 | Ambos | Sí |
| DEVOL | ORDENES | Base_entrega_Tac | ORDENES | M:M | Ambos | Sí |
| DEVOL | ORDENES | MA_UO | Proyecto mandante | M:M | Ambos | No |
| QB_D | nombre | Consolidado_ONF | Nombre | 1:1 | Ambos | Sí |
| QB | nombre | Consolidado_ONF | Nombre | 1:1 | Ambos | Sí |
| SI | nombre | Consolidado_ONF | Nombre | 1:1 | Ambos | Sí |
| CONSOLIDADO_QB | nombre | Consolidado_ONF | Nombre | 1:1 | Ambos | Sí |
| AC | ID SubGrupo | Consolidado_ONF | Nombre | 1:1 | Ambos | Sí |
| Pruebas ONT | nombre | Consolidado_ONF | Nombre | 1:1 | Ambos | Sí |
| MA_UO | Record ID# | MA_UOV2 | Record ID# | 1:1 | Ambos | Sí |
| MA_UOV2 | Proyecto mandante | Consolidado_ONF | Nombre | M:1 | Único | No |
| Consolidado_ONF | Nombre | Gestion ONF CL | Proyecto | 1:1 | Ambos | Sí |
| Pruebas ONT | nombre | Gestion ONF PONT | Proyecto | 1:1 | Ambos | Sí |

## Diseño del modelo

El modelo sigue un patrón **hub and spoke**: el ID de proyecto (`Consolidado_ONF[Nombre]`) es la llave que conecta todas las fuentes. Así cualquier segmentador de la tabla maestra (contratista, central, mes de target, tipo, fuente) filtra al mismo tiempo calidad, pruebas ONT, mano de obra y logística.

**Decisiones y trade-offs:**
- Se priorizó la **velocidad de entrega** y que la operación pudiera usarlo en el día a día. Por eso la tabla maestra es ancha y refleja directamente la planilla de control que ya usaba el equipo.
- Los filtros bidireccionales permiten que, por ejemplo, filtrar por estado de calidad también filtre la mano de obra. El costo es posible ambigüedad y menor rendimiento. En la v2 propuesta se reemplazan por un esquema en estrella (ver README, sección 7).
