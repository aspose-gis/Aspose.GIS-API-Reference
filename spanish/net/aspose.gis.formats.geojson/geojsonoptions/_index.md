---
title: "Clase GeoJsonOptions"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Formats.GeoJson.GeoJsonOptions. Opciones específicas del controlador para el formato GeoJSON"
type: docs
weight: 1900
url: /es/net/aspose.gis.formats.geojson/geojsonoptions/
---
## GeoJsonOptions class

Opciones específicas del controlador para el formato GeoJSON.

```csharp
public class GeoJsonOptions : DriverOptions
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [GeoJsonOptions](geojsonoptions/)() | Crear una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.geojson/geojsonoptions/arrayasstring/) { get; set; } | Indica si exponer matrices JSon de cadenas, enteros o reales como cadena. |
| [AttributesSkip](../../aspose.gis.formats.geojson/geojsonoptions/attributesskip/) { get; set; } | controla la traducción de atributos: sí - omitir todos los atributos |
| [AutoId](../../aspose.gis.formats.geojson/geojsonoptions/autoid/) { get; set; } | Generar IDs automáticamente |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina si cerrar un LinearRing sin cerrar en cada geometría. El valor predeterminado es `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina si agregar un nuevo punto en el medio de cada segmento de la geometría. El valor predeterminado es `false`. |
| [DateAsString](../../aspose.gis.formats.geojson/geojsonoptions/dateasstring/) { get; set; } | Indica si exponer fechas/horas/fecha-hora JSon como cadena. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina si eliminar puntos cercanos en cada geometría. El valor predeterminado es `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distancia para [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). El valor predeterminado es `0`. |
| [Description](../../aspose.gis.formats.geojson/geojsonoptions/description/) { get; set; } | Descripción a nivel de colección de características (para la creación de capas) |
| [GeometryAsCollection](../../aspose.gis.formats.geojson/geojsonoptions/geometryascollection/) { get; set; } | controla la traducción de geometrías: sí - envolver geometrías con el tipo GeometryCollection |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolerancia a usar para linearizar geometrías curvas. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a la coordenada M cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [Name](../../aspose.gis.formats.geojson/geojsonoptions/name/) { get; set; } | Nombre a nivel de colección de características (para la creación de capas) |
| [NestedPropertiesSeparator](../../aspose.gis.formats.geojson/geojsonoptions/nestedpropertiesseparator/) { get; set; } | Obtiene o establece una cadena que se usa para separar los componentes de atributos anidados. El valor predeterminado es \"_\". |
| [ReadBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/readboundingboxes/) { get; set; } | Determina si las cajas delimitadoras ('bbox') deben leerse como atributos con un nombre 'bbox_0', 'bbox_1', etc. El valor predeterminado es `false`. La cadena [`NestedPropertiesSeparator`](./nestedpropertiesseparator/) se usa en los nombres bbox_0, bbox_1, .. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina si eliminar puntos que yacen en el mismo segmento en cada geometría. El valor predeterminado es `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distancia para [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). El valor predeterminado es `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina si las geometrías deben validarse cuando se añaden a la capa. Si se establece en `true`, se llama a [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) para cada geometría al añadirla a la capa, y si la validación falla ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) es `false`), se lanza una [`GisException`](../../aspose.gis/gisexception/). |
| [WriteBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/writeboundingboxes/) { get; set; } | Determina si los objetos GeoJSON deben incluir información sobre el rango de coordenadas de sus geometrías. Si se establece en `true`, se genera un miembro \"bbox\" para cada geometría (no nula) cuando se agrega a la capa. El valor predeterminado es `false`. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina si se permite la transformación de polígono o multipolígono a linestring. El valor predeterminado es `false`. |
| [WriteUnsetAttribute](../../aspose.gis.formats.geojson/geojsonoptions/writeunsetattribute/) { get; set; } | Indica si escribir atributos no establecidos añadiendo el valor 'null' |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a las coordenadas X e Y cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) que se aplicará a la coordenada Z cuando las geometrías se añadan al [`VectorLayer`](../../aspose.gis/vectorlayer/) o cuando se lean del [`VectorLayer`](../../aspose.gis/vectorlayer/). El valor predeterminado es [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Ver también

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.GeoJson](../../aspose.gis.formats.geojson/)
* assembly [Aspose.GIS](../../)


