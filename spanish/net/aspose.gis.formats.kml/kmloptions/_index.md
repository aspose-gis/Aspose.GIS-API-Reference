---
title: "Clase KmlOptions"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Formats.Kml.KmlOptions. Opciones específicas del controlador para el formato KML"
type: docs
weight: 2050
url: /es/net/aspose.gis.formats.kml/kmloptions/
---
## KmlOptions class

Opciones específicas del controlador para el formato KML.

```csharp
public class KmlOptions : DriverOptions
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [KmlOptions](kmloptions/)() | Crear una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AltitudeMode](../../aspose.gis.formats.kml/kmloptions/altitudemode/) { get; set; } | Le permite especificar los AltitudeModes a usar para geometrías KML |
| [AutoId](../../aspose.gis.formats.kml/kmloptions/autoid/) { get; set; } | Generar IDs automáticamente |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina si cerrar un LinearRing sin cerrar en cada geometría. El valor predeterminado es `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina si agregar un nuevo punto en el medio de cada segmento de la geometría. El valor predeterminado es `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina si eliminar puntos cercanos en cada geometría. El valor predeterminado es `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distancia para [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). El valor predeterminado es `0`. |
| [DocumentId](../../aspose.gis.formats.kml/kmloptions/documentid/) { get; set; } | Se usa para especificar el id del nodo raíz 'Document' |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolerancia a usar para linearizar geometrías curvas. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a la coordenada M cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina si eliminar puntos que yacen en el mismo segmento en cada geometría. El valor predeterminado es `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distancia para [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). El valor predeterminado es `0`. |
| [SymbolToReplaceInvalidChars](../../aspose.gis.formats.kml/kmloptions/symboltoreplaceinvalidchars/) { get; set; } | Determina qué símbolo se usará para reemplazar caracteres inválidos al leer. El reemplazo se omite si el valor es '\\0'. Por defecto el valor es el carácter '\\0'. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina si las geometrías deben validarse cuando se añaden a la capa. Si se establece en `true`, se llama a [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) para cada geometría al añadirla a la capa, y si la validación falla ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) es `false`), se lanza una [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina si se permite la transformación de polígono o multipolígono a linestring. El valor predeterminado es `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a las coordenadas X e Y cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a la coordenada Z cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Ver también

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Kml](../../aspose.gis.formats.kml/)
* assembly [Aspose.GIS](../../)


