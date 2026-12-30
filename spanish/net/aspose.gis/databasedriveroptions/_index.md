---
title: "Clase DatabaseDriverOptions"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Aspose.Gis.DatabaseDriverOptions class. Opciones para un DatabaseDriver"
type: docs
weight: 1420
url: /es/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

Opciones para un [`DatabaseDriver`](../databasedriver/).

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina si cerrar un LinearRing sin cerrar en cada geometría. El valor predeterminado es `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina si agregar un nuevo punto en el medio de cada segmento de la geometría. El valor predeterminado es `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina si eliminar puntos cercanos en cada geometría. El valor predeterminado es `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distancia para [`DeleteNearPoints`](../driveroptions/deletenearpoints/). Por defecto es `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolerancia a usar para linearizar geometrías curvas. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../precisionmodel/) que se aplicará a la coordenada M cuando se añadan geometrías al [`VectorLayer`](../vectorlayer/) o cuando se lean del [`VectorLayer`](../vectorlayer/). El valor predeterminado es [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina si eliminar puntos que yacen en el mismo segmento en cada geometría. El valor predeterminado es `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distancia para [`SimplifySegments`](../driveroptions/simplifysegments/). Por defecto es `0`. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | Determina cómo debe manejarse el SRS de geometrías desconocidas para la base de datos cuando se añaden a la capa. El valor predeterminado es ThrowException. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina si las geometrías deben validarse cuando se añaden a la capa. Si se establece en `true`, se llama a [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) para cada geometría cuando se añade a la capa, y si la validación falla ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) es `false`), se lanza una [`GisException`](../gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina si se permite la transformación de polígono o multipolígono a linestring. El valor predeterminado es `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../precisionmodel/) que se aplicará a las coordenadas X e Y cuando se añadan geometrías al [`VectorLayer`](../vectorlayer/) o cuando se lean del [`VectorLayer`](../vectorlayer/). El valor predeterminado es [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../precisionmodel/) que se aplicará a la coordenada Z cuando se añadan geometrías al [`VectorLayer`](../vectorlayer/) o cuando se lean del [`VectorLayer`](../vectorlayer/). El valor predeterminado es [`Exact`](../precisionmodel/exact/). |

### Ver también

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


