---
title: "Clase CsvOptions"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Formats.Csv.CsvOptions. Opciones específicas del controlador para el formato CSV"
type: docs
weight: 1700
url: /es/net/aspose.gis.formats.csv/csvoptions/
---
## CsvOptions class

Opciones específicas del controlador para el formato CSV.

```csharp
public class CsvOptions : DriverOptions
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [CsvOptions](csvoptions/)() | Crear una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina si cerrar un LinearRing sin cerrar en cada geometría. El valor predeterminado es `false`. |
| [ColumnM](../../aspose.gis.formats.csv/csvoptions/columnm/) { get; set; } | Obtiene o establece el nombre de la columna que contiene el valor de la coordenada M. El valor predeterminado es `null`. |
| [ColumnWkt](../../aspose.gis.formats.csv/csvoptions/columnwkt/) { get; set; } | Obtiene o establece el nombre de la columna que contiene Well-Known Text para representar la geometría. El valor predeterminado es `null`. |
| [ColumnX](../../aspose.gis.formats.csv/csvoptions/columnx/) { get; set; } | Obtiene o establece el nombre de la columna que contiene el valor de la coordenada X. El valor predeterminado es `null`. |
| [ColumnY](../../aspose.gis.formats.csv/csvoptions/columny/) { get; set; } | Obtiene o establece el nombre de la columna que contiene el valor de la coordenada Y. El valor predeterminado es `null`. |
| [ColumnZ](../../aspose.gis.formats.csv/csvoptions/columnz/) { get; set; } | Obtiene o establece el nombre de la columna que contiene el valor de la coordenada Z. El valor predeterminado es `null`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina si agregar un nuevo punto en el medio de cada segmento de la geometría. El valor predeterminado es `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina si eliminar puntos cercanos en cada geometría. El valor predeterminado es `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distancia para [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). El valor predeterminado es `0`. |
| [Delimiter](../../aspose.gis.formats.csv/csvoptions/delimiter/) { get; set; } | Obtiene o establece un carácter que se usa como delimitador para separar valores. El valor predeterminado es ','. |
| [DoubleQuoteEscape](../../aspose.gis.formats.csv/csvoptions/doublequoteescape/) { get; set; } | Obtiene o establece un carácter que se usa como carácter de escape para comillas dobles. El valor predeterminado es '\\"'. |
| [HasAttributeNames](../../aspose.gis.formats.csv/csvoptions/hasattributenames/) { get; set; } | Determina si existe una fila de encabezado con nombres de atributos. El valor predeterminado es `true`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolerancia a usar para linearizar geometrías curvas. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a la coordenada M cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina si eliminar puntos que yacen en el mismo segmento en cada geometría. El valor predeterminado es `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distancia para [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). El valor predeterminado es `0`. |
| [StartLineNumber](../../aspose.gis.formats.csv/csvoptions/startlinenumber/) { get; set; } | Obtiene o establece un número de línea basado en cero que será el primero al leer los datos. El valor predeterminado es 0. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina si las geometrías deben validarse cuando se añaden a la capa. Si se establece en `true`, se llama a [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) para cada geometría al añadirla a la capa, y si la validación falla ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) es `false`), se lanza una [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina si se permite la transformación de polígono o multipolígono a linestring. El valor predeterminado es `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a las coordenadas X e Y cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a la coordenada Z cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Ver también

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Csv](../../aspose.gis.formats.csv/)
* assembly [Aspose.GIS](../../)


