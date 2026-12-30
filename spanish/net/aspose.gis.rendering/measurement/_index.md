---
title: "Estructura Measurement"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Estructura Aspose.Gis.Rendering.Measurement. Un número que indica una medida de renderizado"
type: docs
weight: 4190
url: /es/net/aspose.gis.rendering/measurement/
---
## Measurement structure

Un número que indica una medida de renderizado.

```csharp
public struct Measurement
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Measurement](measurement/)(double, Unit) | Crea una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| static [Zero](../../aspose.gis.rendering/measurement/zero/) { get; } | Una medida de longitud cero. |
| [Unit](../../aspose.gis.rendering/measurement/unit/) { get; } | Una unidad de medida. |
| [Value](../../aspose.gis.rendering/measurement/value/) { get; } | Un número que indica la longitud de la medida. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Inches](../../aspose.gis.rendering/measurement/inches/)(double) | Devuelve una nueva instancia de `Measurement` que representa la longitud en pulgadas. |
| static [MapUnits](../../aspose.gis.rendering/measurement/mapunits/)(double) | Devuelve una nueva instancia de `Measurement` que representa la longitud en unidades de Referencia Espacial de mapas. |
| static [MetersOnEarth](../../aspose.gis.rendering/measurement/metersonearth/)(double) | Devuelve una nueva instancia de `Measurement` que representa la longitud en metros en la Tierra. |
| static [Millimeters](../../aspose.gis.rendering/measurement/millimeters/)(double) | Devuelve una nueva instancia de `Measurement` que representa la longitud en milímetros. |
| static [Pixels](../../aspose.gis.rendering/measurement/pixels/)(double) | Devuelve una nueva instancia de `Measurement` que representa la longitud en píxeles. |
| static [Points](../../aspose.gis.rendering/measurement/points/)(double) | Devuelve una nueva instancia de `Measurement` que representa la longitud en puntos. |
| override [ToString](../../aspose.gis.rendering/measurement/tostring/)() | Devuelve esta instancia convertida a cadena. |
| [operator /](../../aspose.gis.rendering/measurement/op_division/) | Dividir la medida por un factor. |
| [implicit operator](../../aspose.gis.rendering/measurement/op_implicit/) | Devuelve una nueva instancia de `Measurement` que representa la longitud en píxeles. |
| [operator *](../../aspose.gis.rendering/measurement/op_multiply/) | Multiplica la medida por un factor. |

### Ver también

* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


