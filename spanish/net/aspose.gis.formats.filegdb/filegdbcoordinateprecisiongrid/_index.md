---
title: "Clase FileGdbCoordinatePrecisionGrid"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid clase. Una cuadrícula de precisión de coordenadas dentro de una capa FileGDB"
type: docs
weight: 1840
url: /es/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Una cuadrícula de precisión de coordenadas dentro de una capa FileGDB.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | El constructor predeterminado. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | Obtiene o establece el origen de la coordenada M. Si se establece en `null`, se usa el valor predeterminado. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | Obtiene o establece la escala de la coordenada M. Si se establece en `null`, se usa el valor predeterminado. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | Obtiene o establece el origen de la coordenada X. Si se establece en `null` se usa el valor predeterminado. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | Obtiene o establece la escala de las coordenadas X e Y. Si se establece en `null` se usa el valor predeterminado. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Obtiene o establece el origen de la coordenada Y. Si se establece en `null` se usa el valor predeterminado. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Obtiene o establece el origen de la coordenada Z. Si se establece en `null` se usa el valor predeterminado. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Obtiene o establece la escala de la coordenada Z. Si se establece en `null` se usa el valor predeterminado. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | Crea un nuevo `FileGdbCoordinatePrecisionGrid` de modo que todos los valores dentro de un rectángulo sean representables. |

## Observaciones

La cuadrícula de precisión de coordenadas define el dominio válido y la resolución de las coordenadas en la capa FileGDB. Origen define la ruta a la cuadrícula de precisión de coordenadas en el espacio. Escala define la resolución (cuanto mayor es la escala, más precisos son los valores escritos). La cuadrícula de precisión especifica el rango válido de valores para las coordenadas:

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

Cada coordenada en el [`VectorLayer`](../../aspose.gis/vectorlayer/) debe estar dentro de este rango. Las coordenadas que estén fuera del rango pueden causar errores de lectura más adelante y serán procesadas incorrectamente por ArcGIS. Si no especifica ninguna propiedad (déjelas `null`) se usarán los valores predeterminados. Los valores predeterminados dependen del [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) del [`VectorLayer`](../../aspose.gis/vectorlayer/). Para los [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) geográficos los valores predeterminados son:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

Para los [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) proyectados los valores predeterminados son:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

donde `XYTolerance`, `ZTolerance` y `MTolerance` son valores de [`FileGdbOptions`](../filegdboptions/).

### Ver también

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


