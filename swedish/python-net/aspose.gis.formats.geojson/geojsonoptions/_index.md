---
title: "GeoJsonOptions klass"
type: docs
weight: 20
url: /sv/python-net/aspose.gis.formats.geojson/geojsonoptions/
---

**Summary:** Driver-specific options for GeoJSON format.

**Module:** [aspose.gis.formats.geojson](/psd/python-net/aspose.gis.formats.geojson/)

**Full Name:** aspose.gis.formats.geojson.GeoJsonOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beskrivning** |
| :- | :- |
| [GeoJsonOptions()](#GeoJsonOptions__1) | Skapa ny instans. |
## **Properties**
| **Name** | **Type** | **Access** | **Beskrivning** |
| :- | :- | :- | :- |
| array_as_string | bool | r/w | Om JSon-arrayer av strängar, heltal eller reella tal ska exponeras som sträng. |
| attributes_skip | bool | r/w | styr översättning av attribut: ja - hoppa över alla attribut |
| auto_id | [AutoIds](/psd/python-net/aspose.gis/autoids) | r/w | Autogenerera ID:n |
| close_linear_ring | bool | r/w | Avgör om en oöppnad [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) ska stängas i varje geometri. Standardvärdet är <see langword="false" />. |
| create_midpoints | bool | r/w | Avgör om en ny punkt ska läggas till i mitten av varje segment i geometrin. Standardvärdet är <see langword="false" />. |
| date_as_string | bool | r/w | Om JSon datum/tid/datum-tid ska exponeras som sträng. |
| delete_near_points | bool | r/w | Avgör om närliggande punkter ska tas bort i varje geometri. Standardvärdet är <see langword="false" />. |
| delete_near_points_distance | double | r/w | Bestämmer avstånd för [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/). Standardvärdet är <see langword=\"0\" />. |
| beskrivning | string | r/w | Beskrivning på funktionssamlingens nivå (för lager skapande) |
| geometry_as_collection | bool | r/w | Kontrollera översättning av geometrier: ja - slå in geometrier med GeometryCollection-typ |
| linearization_tolerance | double | r/w | En tolerans som används för att linjärisera kurvgeometrier. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | En [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) som kommer att tillämpas på M-koordinaten<br/>            när geometrier läggs till i [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eller när de läses från [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Standardvärdet är [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| namn | string | r/w | Namn på funktionssamlingens nivå (för lager skapande) |
| nested_properties_separator | string | r/w | Hämtar eller anger en sträng som används för att separera komponenter i nästlade attribut.<br/>            Standard är \"_\". |
| read_bounding_boxes | bool | r/w | Bestämmer om begränsningsrutor ('bbox') ska läsas som attribut med namn 'bbox_0', 'bbox_1' osv.<br/>            Standardvärdet är <see langword=\"false\" />.<br/>            Strängen [GeoJsonOptions.nested_properties_separator](/psd/python-net/aspose.gis.formats.geojson/geojsonoptions/) används i namn som bbox_0, bbox_1,.. |
| simplify_segments | bool | r/w | Bestämmer om punkter som ligger på samma segment i varje geometri ska tas bort. Standardvärdet är <see langword=\"false\" />. |
| simplify_segments_distance | double | r/w | Bestämmer avstånd för [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/). Standardvärdet är <see langword=\"0\" />. |
| validate_geometries_on_write | bool | r/w | Bestämmer om geometrier ska valideras när de läggs till i lagret.<br/>            Om den är satt till <see langword=\"true\" />, [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) anropas för varje<br/>            geometri när den läggs till i lagret, och om valideringen misslyckas ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) är <see langword=\"false\" />), [GisException](/psd/python-net/aspose.gis/gisexception/) kastas. |
| write_bounding_boxes | bool | r/w | Bestämmer om GeoJSON-objekt ska inkludera information om koordinatområdet för sina geometrier.<br/>            Om satt till <see langword=\"true\" />, genereras ett medlem \"bbox\" för varje geometri (inte null) när den läggs till i lagret.<br/>            Standardvärdet är <see langword=\"false\" />. |
| write_polygons_as_lines | bool | r/w | Bestämmer om omvandling av polygon eller multipolygon till linjesträng är tillåten. Standardvärdet är <see langword=\"false\" />. |
| write_unset_attribute | bool | r/w | Om odefinierade attribut ska skrivas genom att lägga till värdet 'null' |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | En [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) som kommer att tillämpas på X- och Y-koordinaterna<br/>            när geometrier läggs till i [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eller när de läses från [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Standardvärdet är [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | En [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) som kommer att tillämpas på Z-koordinaten<br/>            när geometrier läggs till i [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eller när de läses från [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Standardvärdet är [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: GeoJsonOptions() {#GeoJsonOptions__1}


```
 GeoJsonOptions() 
```

Skapa ny instans.

