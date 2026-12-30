---
title: "GmlOptions Klasse"
type: docs
weight: 20
url: /nl/python-net/aspose.gis.formats.gml/gmloptions/
---

**Summary:** Driver-specific options for GML format.

**Module:** [aspose.gis.formats.gml](/psd/python-net/aspose.gis.formats.gml/)

**Full Name:** aspose.gis.formats.gml.GmlOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beschrijving** |
| :- | :- |
| [GmlOptions()](#GmlOptions__1) | Maak een nieuwe instantie. |
## **Properties**
| **Name** | **Type** | **Access** | **Beschrijving** |
| :- | :- | :- | :- |
| application_namespace | string | r/w | Dit specificeert een aangepaste namespace die wordt gebruikt als de toepassingsnamespace voor het genereren van het gml-document. |
| close_linear_ring | bool | r/w | Bepaalt of een niet-gesloten [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) in elke geometrie moet worden gesloten. Standaard is <see langword="false" />. |
| create_midpoints | bool | r/w | Bepaalt of er een nieuw punt in het midden van elk segment van de geometrie moet worden toegevoegd. Standaard is <see langword="false" />. |
| delete_near_points | bool | r/w | Bepaalt of naburige punten in elke geometrie moeten worden verwijderd. Standaard is <see langword="false" />. |
| delete_near_points_distance | double | r/w | Bepaalt de afstand voor [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/). Standaard is <see langword=\"0\" />. |
| linearization_tolerance | double | r/w | Een tolerantie die wordt gebruikt om kromme geometrieën te lineariseren. |
| load_schemas_from_internet | bool | r/w | Bepaalt of Aspose.GIS toestemming heeft om XML-schema's van internet te laden.<br/>            Als ingesteld op <see langword="false" />, worden schema's met absolute URI's die niet beginnen met 'file://' niet geladen.<br/>            Standaard is <see langword="false" />. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Een [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) die wordt toegepast op de M-coördinaat<br/>            wanneer geometrieën worden toegevoegd aan de [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            De standaardwaarde is [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| nested_properties_separator | string | r/w | Haalt een string op of stelt deze in die wordt gebruikt om componenten van geneste attributen te scheiden.<br/>            Standaard is \"_\". |
| restore_schema | bool | r/w | Bepaalt of Aspose.GIS mag attributen parseren in een Gml‑bestand waarin een XML‑schema ontbreekt of niet kan worden geladen.<br/>            Als ingesteld op <see langword=\"true\" />, vereist de Aspose.GIS-lezer niet de aanwezigheid van een XML‑schema.<br/>            Standaard is <see langword=\"false\" />. |
| schema_location | string | r/w | Spatiegescheiden lijst van URI‑paren. De eerste URI in elk paar is een URI van de namespace, de tweede URI is een pad naar het XML‑schema van de namespace.<br/>            Als ingesteld op <see langword=\"null\" />, zal [GmlDriver](/psd/python-net/aspose.gis.formats.gml/gmldriver/) proberen schemaLocation te lezen uit het root‑element van het document.<br/>            Standaard is <see langword=\"null\" />. |
| simplify_segments | bool | r/w | Bepaalt of punten die op hetzelfde segment liggen in elke geometrie worden verwijderd. Standaard is <see langword=\"false\" />. |
| simplify_segments_distance | double | r/w | Bepaalt de afstand voor [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/). Standaard is <see langword=\"0\" />. |
| validate_geometries_on_write | bool | r/w | Bepaalt of geometrieën gevalideerd moeten worden wanneer ze aan de laag worden toegevoegd.<br/>            Als ingesteld op <see langword=\"true\" />, wordt [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) voor elke<br/>            geometrie aangeroepen wanneer deze aan de laag wordt toegevoegd, en als de validatie mislukt ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) is <see langword=\"false\" />), wordt [GisException](/psd/python-net/aspose.gis/gisexception/) gegooid. |
| write_polygons_as_lines | bool | r/w | Bepaalt of transformatie van polygon of multipolygon naar linestring is toegestaan. Standaard is <see langword=\"false\" />. |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Een [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) die wordt toegepast op X- en Y-coördinaten<br/>            wanneer geometrieën worden toegevoegd aan de [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            De standaardwaarde is [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Een [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) die wordt toegepast op de Z-coördinaat<br/>            wanneer geometrieën worden toegevoegd aan de [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            De standaardwaarde is [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: GmlOptions() {#GmlOptions__1}


```
 GmlOptions() 
```

Maak een nieuwe instantie.

