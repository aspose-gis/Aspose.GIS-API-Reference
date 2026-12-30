---
title: "GmlOptions-klass"
type: docs
weight: 20
url: /sv/python-net/aspose.gis.formats.gml/gmloptions/
---

**Summary:** Driver-specific options for GML format.

**Module:** [aspose.gis.formats.gml](/psd/python-net/aspose.gis.formats.gml/)

**Full Name:** aspose.gis.formats.gml.GmlOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beskrivning** |
| :- | :- |
| [GmlOptions()](#GmlOptions__1) | Skapa ny instans. |
## **Properties**
| **Name** | **Type** | **Access** | **Beskrivning** |
| :- | :- | :- | :- |
| application_namespace | string | r/w | Detta anger ett anpassat namnrymd som ska användas som applikationsnamnrymd för att generera gml-dokumentet. |
| close_linear_ring | bool | r/w | Avgör om en oöppnad [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) ska stängas i varje geometri. Standardvärdet är <see langword="false" />. |
| create_midpoints | bool | r/w | Avgör om en ny punkt ska läggas till i mitten av varje segment i geometrin. Standardvärdet är <see langword="false" />. |
| delete_near_points | bool | r/w | Avgör om närliggande punkter ska tas bort i varje geometri. Standardvärdet är <see langword="false" />. |
| delete_near_points_distance | double | r/w | Bestämmer avstånd för [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/). Standardvärdet är <see langword=\"0\" />. |
| linearization_tolerance | double | r/w | En tolerans som används för att linjärisera kurvgeometrier. |
| load_schemas_from_internet | bool | r/w | Bestämmer om Aspose.GIS får ladda XML-schema från Internet.<br/>            Om den är satt till <see langword=\"false\" />, kommer scheman med absoluta URI:er som inte börjar med 'file://' inte att laddas.<br/>            Standard är <see langword=\"false\" />. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | En [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) som kommer att tillämpas på M-koordinaten<br/>            när geometrier läggs till i [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eller när de läses från [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Standardvärdet är [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| nested_properties_separator | string | r/w | Hämtar eller anger en sträng som används för att separera komponenter i nästlade attribut.<br/>            Standard är \"_\". |
| restore_schema | bool | r/w | Bestämmer om Aspose.GIS får tolka attribut i en Gml-fil där ett XML-schema saknas eller inte kan laddas.<br/>            Om den är satt till <see langword=\"true\" />, kräver inte Aspose.GIS-läsaren närvaron av ett XML-schema.<br/>            Standard är <see langword=\"false\" />. |
| schema_location | string | r/w | Mellanslagsseparerad lista med URI-par. Första URI i varje par är en URI för namnrymden, andra URI är en sökväg till XML-schemat för namnrymden.<br/>            Om den är satt till <see langword=\"null\" />, kommer [GmlDriver](/psd/python-net/aspose.gis.formats.gml/gmldriver/) att försöka läsa schemaLocation från dokumentets rottag.<br/>            Standard är <see langword=\"null\" />. |
| simplify_segments | bool | r/w | Bestämmer om punkter som ligger på samma segment i varje geometri ska tas bort. Standardvärdet är <see langword=\"false\" />. |
| simplify_segments_distance | double | r/w | Bestämmer avstånd för [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/). Standardvärdet är <see langword=\"0\" />. |
| validate_geometries_on_write | bool | r/w | Bestämmer om geometrier ska valideras när de läggs till i lagret.<br/>            Om den är satt till <see langword=\"true\" />, [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) anropas för varje<br/>            geometri när den läggs till i lagret, och om valideringen misslyckas ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) är <see langword=\"false\" />), [GisException](/psd/python-net/aspose.gis/gisexception/) kastas. |
| write_polygons_as_lines | bool | r/w | Bestämmer om omvandling av polygon eller multipolygon till linjesträng är tillåten. Standardvärdet är <see langword=\"false\" />. |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | En [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) som kommer att tillämpas på X- och Y-koordinaterna<br/>            när geometrier läggs till i [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eller när de läses från [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Standardvärdet är [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | En [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) som kommer att tillämpas på Z-koordinaten<br/>            när geometrier läggs till i [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eller när de läses från [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Standardvärdet är [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: GmlOptions() {#GmlOptions__1}


```
 GmlOptions() 
```

Skapa ny instans.

