---
title: "CsvOptions-klass"
type: docs
weight: 20
url: /sv/python-net/aspose.gis.formats.csv/csvoptions/
---

**Summary:** Driver-specific options for CSV format.

**Module:** [aspose.gis.formats.csv](/psd/python-net/aspose.gis.formats.csv/)

**Full Name:** aspose.gis.formats.csv.CsvOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beskrivning** |
| :- | :- |
| [CsvOptions()](#CsvOptions__1) | Skapa ny instans. |
## **Properties**
| **Name** | **Type** | **Access** | **Beskrivning** |
| :- | :- | :- | :- |
| close_linear_ring | bool | r/w | Avgör om en oöppnad [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) ska stängas i varje geometri. Standardvärdet är <see langword="false" />. |
| column_m | string | r/w | Hämtar eller anger ett namn på kolumn som innehåller M‑koordinatvärdet.<br/>            Standard är <see langword=\"null\" />. |
| column_wkt | string | r/w | Hämtar eller anger ett namn på kolumn som innehåller Well‑Known Text för att representera geometri.<br/>            Standard är <see langword=\"null\" />. |
| column_x | string | r/w | Hämtar eller anger ett namn på kolumn som innehåller X‑koordinatvärdet.<br/>            Standard är <see langword=\"null\" />. |
| column_y | string | r/w | Hämtar eller anger ett namn på kolumn som innehåller Y‑koordinatvärde.<br/>            Standard är <see langword=\"null\" />. |
| column_z | string | r/w | Hämtar eller anger ett namn på kolumn som innehåller Z‑koordinatvärde.<br/>            Standard är <see langword=\"null\" />. |
| create_midpoints | bool | r/w | Avgör om en ny punkt ska läggas till i mitten av varje segment i geometrin. Standardvärdet är <see langword="false" />. |
| delete_near_points | bool | r/w | Avgör om närliggande punkter ska tas bort i varje geometri. Standardvärdet är <see langword="false" />. |
| delete_near_points_distance | double | r/w | Bestämmer avstånd för [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/). Standardvärdet är <see langword=\"0\" />. |
| avgränsare | char | r/w | Hämtar eller anger ett tecken som används som avgränsare för att separera värden.<br/>            Standard är ','. |
| double_quote_escape | char | r/w | Hämtar eller anger ett tecken som används som escape‑tecken för dubbla citationstecken.<br/>            Standard är '\\"'. |
| has_attribute_names | bool | r/w | Avgör om en rubrikrad med attributnamn finns.<br/>            Standard är <see langword=\"true\" />. |
| linearization_tolerance | double | r/w | En tolerans som används för att linjärisera kurvgeometrier. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | En [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) som kommer att tillämpas på M-koordinaten<br/>            när geometrier läggs till i [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eller när de läses från [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Standardvärdet är [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| simplify_segments | bool | r/w | Bestämmer om punkter som ligger på samma segment i varje geometri ska tas bort. Standardvärdet är <see langword=\"false\" />. |
| simplify_segments_distance | double | r/w | Bestämmer avstånd för [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/). Standardvärdet är <see langword=\"0\" />. |
| start_line_number | int | r/w | Hämtar eller anger ett nollbaserat radnummer som blir den första när data läses.<br/>            Standard är 0. |
| validate_geometries_on_write | bool | r/w | Bestämmer om geometrier ska valideras när de läggs till i lagret.<br/>            Om den är satt till <see langword=\"true\" />, [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) anropas för varje<br/>            geometri när den läggs till i lagret, och om valideringen misslyckas ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) är <see langword=\"false\" />), [GisException](/psd/python-net/aspose.gis/gisexception/) kastas. |
| write_polygons_as_lines | bool | r/w | Bestämmer om omvandling av polygon eller multipolygon till linjesträng är tillåten. Standardvärdet är <see langword=\"false\" />. |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | En [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) som kommer att tillämpas på X- och Y-koordinaterna<br/>            när geometrier läggs till i [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eller när de läses från [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Standardvärdet är [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | En [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) som kommer att tillämpas på Z-koordinaten<br/>            när geometrier läggs till i [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eller när de läses från [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Standardvärdet är [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: CsvOptions() {#CsvOptions__1}


```
 CsvOptions() 
```

Skapa ny instans.

