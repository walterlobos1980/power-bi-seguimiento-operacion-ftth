# Lógica DAX y Power Query

Fragmentos representativos de la lógica del dashboard. Se omitieron las rutas reales de SharePoint/OneDrive.

---

## 1. Semáforo de atraso de ingeniería (DAX, columna calculada)

Clasifica cada proyecto según los días que faltan para la fecha de compromiso de diseño.

```dax
Atraso_Ing_1 =
VAR DiasRestantes =
    DATEDIFF ( TODAY (), 'Consolidado_ONF'[Fecha Compromiso Ing], DAY )
RETURN
    IF ( DiasRestantes < 0, "Atrasado",
        IF ( DiasRestantes = 0, "Vence hoy",
            IF ( DiasRestantes <= 2, "Por vencer", "En tiempo" ) ) )
```

> 💡 Mejora v2: `SWITCH(TRUE(), ...)` es más legible. Como medida, el semáforo se recalcularía al consultar y no solo al actualizar.

---

## 2. Valorización de mano de obra (DAX, columnas calculadas en `MA_UO`)

Cada unidad de obra tiene puntos base (PB) y cantidades en tres etapas: **cubicada** (presupuesto), **informada** (As-Built del contratista) y **aprobada** (validada por el mandante).

```dax
PB Cubicado        = MA_UO[Mano de Obra - PB] * MA_UO[MO-Cantidad Cubicada]
PB_Informado       = MA_UO[Mano de Obra - PB] * MA_UO[MO-Cantidad Informada]
PB Aprobado        = MA_UO[Mano de Obra - PB] * MA_UO[MO-Cantidad Aprobada]

MO Q Dif           = MA_UO[MO-Cantidad Aprobada] - MA_UO[MO-Cantidad Informada]
DIF_MOI-MOC        = MA_UO[Valorizacion MO Informada] - MA_UO[Valorizacion MO Cubicada]
MO CLP Dif A-I     = MA_UO[Valorizacion MO Aprobada]  - MA_UO[Valorizacion MO Informada]

Precio_Contratista = MA_UO[Precio Especialidad Aux] / 2
MO Informada EEAA  = MA_UO[Precio_Contratista] * MA_UO[Mano de Obra - PB] * MA_UO[MO-Cantidad Informada]
```

Con estas columnas, las páginas de facturación concilian **lo presupuestado, lo ejecutado y lo aprobado**, y calculan el pago a cada contratista.

---

## 3. Dimensión Calendario (DAX)

```dax
Calendario = CALENDAR ( DATE ( 2024, 1, 1 ), DATE ( 2026, 12, 31 ) )

FechaSk   = Calendario[Año] * 10000 + Calendario[Mes] * 100 + Calendario[Dia]
Semana    = WEEKNUM ( Calendario[Fecha], 2 )
NbSemana  = "W_ " & Calendario[Semana] & "/" & RIGHT ( Calendario[Año], 2 )
AñoMes    = Calendario[Año] & FORMAT ( Calendario[Fecha], "mm" )
Trimestre = ROUNDUP ( Calendario[Mes] / 3, 0 )
Mes_C1    = Calendario[Mes_C] & "-" & RIGHT ( Calendario[Año], 2 )
```

---

## 4. Estado de pruebas ONT (Power Query M)

Regla de negocio que compara recursos asignados, recursos con prueba y pruebas terminadas.

```powerquery
Table.AddColumn(#"Valor reemplazado1", "Estado Pruebas ONT 2", each
    if [Recursos Asignados] > 0 and [Recursos con pruebas ont] = 0
       and [Pruebas ONT Terminadas] = 0 then "Pendiente"
    else if [Recursos Asignados] = 0 and [Recursos con pruebas ont] = 0
       and [Pruebas ONT Terminadas] = 0 then "Sin recursos"
    else if [Pruebas ONT Terminadas] >= [Recursos Asignados] then "Terminado"
    else if [Recursos con pruebas ont] < [Recursos Asignados] then "Parcial"
    else "Parcial")
```
*(Versión simplificada de la regla original, que tiene más casos borde.)*

Antes de aplicar la regla, los nulos se reemplazan por 0 (`Table.ReplaceValue(..., null, 0, ...)`) para que las comparaciones sean confiables.

---

## 5. Proyectos fuera de control: combinación + anti-join (Power Query M)

Une las tres bandejas exportadas del sistema del mandante y se queda solo con los proyectos que **todavía no están** en la tabla maestra. Sirve como alerta de proyectos sin seguimiento.

```powerquery
let
    Origen = Table.Combine({QB_D, QB, SI}),
    SinControl = Table.NestedJoin(
        Origen, {"nombre"},
        Consolidado_ONF, {"Nombre"},
        "Consolidado_ONF", JoinKind.LeftAnti)
in
    SinControl
```

---

## 6. Consumo virtual de materiales (Power Query M)

Enriquece la mano de obra con el avance del proyecto y estima el consumo con la mejor cantidad disponible: aprobada > informada > cubicada.

```powerquery
Origen = Table.NestedJoin(MA_UO, {"Proyecto mandante"},
                          Consolidado_ONF, {"Nombre"}, "Consolidado_ONF", JoinKind.LeftOuter),
...
Table.AddColumn(..., "Consumo Virtual", each
    if [Informe de Avance] = "Terminado" and [UO-Cantidad Aprobada] > 0
        then [UO-Cantidad Aprobada]
    else if [Informe de Avance] = "Terminado" and [UO-Cantidad Informada (As-Built)] > 0
        then [UO-Cantidad Informada (As-Built)]
    else ...)
```

---

## 7. Limpieza estándar de fuentes CSV (Power Query M)

Patrón que se repite en las exportaciones con montos en pesos:

```powerquery
let
    Origen   = Csv.Document(Web.Contents("<ruta SharePoint>/MA_UO.csv"),
                 [Delimiter=",", Encoding=1252]),
    Headers  = Table.PromoteHeaders(Origen, [PromoteAllScalars=true]),
    SinPeso  = Table.ReplaceValue(Headers, "$", "", Replacer.ReplaceText,
                 {"Valorizacion MO Cubicada", "Valorizacion MO Informada", "Valorizacion MO Aprobada"}),
    Tipos    = Table.TransformColumnTypes(SinPeso, {
                 {"Valorizacion MO Cubicada", Currency.Type},
                 {"MO-Cantidad Informada", type number}})
in
    Tipos
```

---

## 8. Marca de actualización (Power Query M)

```powerquery
let
    Origen = DateTime.LocalNow(),
    Tabla  = #table(1, {{Origen}}),
    Final  = Table.RenameColumns(Tabla, {{"Column1", "Fecha"}})
in
    Final
```
Se muestra en una tarjeta en cada página para que el usuario sepa qué tan reciente es la información.
