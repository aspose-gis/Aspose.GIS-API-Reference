---
title: "Clase GmlOptions"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Formats.Gml.GmlOptions. Opciones específicas del controlador para el formato GML"
type: docs
weight: 1960
url: /es/net/aspose.gis.formats.gml/gmloptions/
---
## GmlOptions class

Opciones específicas del controlador para el formato GML.

```csharp
public class GmlOptions : DriverOptions
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [GmlOptions](gmloptions/)() | Crear una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina si cerrar un LinearRing sin cerrar en cada geometría. El valor predeterminado es `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina si agregar un nuevo punto en el medio de cada segmento de la geometría. El valor predeterminado es `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina si eliminar puntos cercanos en cada geometría. El valor predeterminado es `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distancia para [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). El valor predeterminado es `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolerancia a usar para linearizar geometrías curvas. |
| [LoadSchemasFromInternet](../../aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/) { get; set; } | Determina si Aspose.GIS puede cargar esquemas XML desde Internet. Si se establece en `false`, los esquemas con URIs absolutas que no comiencen con 'file://' no se cargarán. El valor predeterminado es `false`. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a la coordenada M cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.gml/gmloptions/nestedpropertiesseparator/) { get; set; } | Obtiene o establece una cadena que se usa para separar los componentes de atributos anidados. El valor predeterminado es \"_\". |
| [RestoreSchema](../../aspose.gis.formats.gml/gmloptions/restoreschema/) { get; set; } | Determina si Aspose.GIS puede analizar atributos en un archivo Gml en el que falta un esquema XML o no se puede cargar. Si se establece en `true`, el lector de Aspose.GIS no requiere la presencia de un esquema XML. El valor predeterminado es `false`. |
| [SchemaLocation](../../aspose.gis.formats.gml/gmloptions/schemalocation/) { get; set; } | Lista de pares de URI separados por espacios. El primer URI de cada par es el URI del espacio de nombres, el segundo URI es una ruta al esquema XML del espacio de nombres. Si se establece en `null`, [`GmlDriver`](../gmldriver/) intentará leer schemaLocation del elemento raíz del documento. El valor predeterminado es `null`. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina si eliminar puntos que yacen en el mismo segmento en cada geometría. El valor predeterminado es `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distancia para [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). El valor predeterminado es `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina si las geometrías deben validarse cuando se añaden a la capa. Si se establece en `true`, se llama a [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) para cada geometría al añadirla a la capa, y si la validación falla ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) es `false`), se lanza una [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina si se permite la transformación de polígono o multipolígono a linestring. El valor predeterminado es `false`. |
| [XmlResolver](../../aspose.gis.formats.gml/gmloptions/xmlresolver/) { get; set; } | Un [`XmlResolver`](./xmlresolver/) utilizado para resolver recursos externos. El valor predeterminado es XmlUrlResolver. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a las coordenadas X e Y cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a la coordenada Z cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Ver también

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gml](../../aspose.gis.formats.gml/)
* assembly [Aspose.GIS](../../)


