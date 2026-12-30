---
title: "GmlOptions Klasse"
type: docs
weight: 20
url: /de/python-net/aspose.gis.formats.gml/gmloptions/
---

**Summary:** Driver-specific options for GML format.

**Module:** [aspose.gis.formats.gml](/psd/python-net/aspose.gis.formats.gml/)

**Full Name:** aspose.gis.formats.gml.GmlOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beschreibung** |
| :- | :- |
| [GmlOptions()](#GmlOptions__1) | Neue Instanz erstellen. |
## **Properties**
| **Name** | **Type** | **Access** | **Beschreibung** |
| :- | :- | :- | :- |
| application_namespace | string | r/w | Dies gibt einen benutzerdefinierten Namespace an, der als Anwendungs‑Namespace für die Erstellung des GML‑Dokuments verwendet wird. |
| close_linear_ring | bool | r/w | Bestimmt, ob ein nicht geschlossener [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) in jeder Geometrie geschlossen wird. Standardwert ist <see langword="false" />. |
| create_midpoints | bool | r/w | Bestimmt, ob ein neuer Punkt in der Mitte zu jedem Segment der Geometrie hinzugefügt wird. Standardwert ist <see langword=\"false\" />. |
| delete_near_points | bool | r/w | Bestimmt, ob nahe Punkte in jeder Geometrie gelöscht werden. Standardwert ist <see langword=\"false\" />. |
| delete_near_points_distance | double | r/w | Bestimmt den Abstand für [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/). Standardwert ist <see langword=\"0\" />. |
| linearization_tolerance | double | r/w | Ein Toleranzwert, der zur Linearisation von Kurvengeometrien verwendet wird. |
| load_schemas_from_internet | bool | r/w | Bestimmt, ob Aspose.GIS das Laden von XML‑Schemata aus dem Internet erlauben darf.<br/>            Wenn auf <see langword=\"false\" /> gesetzt, werden Schemas mit absoluten URIs, die nicht mit 'file://' beginnen, nicht geladen.<br/>            Standard ist <see langword=\"false\" />. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Ein [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/), das auf die M‑Koordinate angewendet wird<br/>            wenn Geometrien zum [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) hinzugefügt werden oder wenn sie aus dem [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) gelesen werden.<br/>            Der Standardwert ist [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| nested_properties_separator | string | r/w | Ruft eine Zeichenkette ab oder legt sie fest, die zum Trennen von Komponenten verschachtelter Attribute verwendet wird.<br/>            Standard ist \"_\". |
| restore_schema | bool | r/w | Bestimmt, ob Aspose.GIS das Parsen von Attributen in einer GML‑Datei erlauben darf, in der ein XML‑Schema fehlt oder nicht geladen werden kann.<br/>            Wenn auf <see langword=\"true\" /> gesetzt, benötigt der Aspose.GIS‑Reader das Vorhandensein eines XML‑Schemas nicht.<br/>            Standard ist <see langword=\"false\" />. |
| schema_location | string | r/w | Durch Leerzeichen getrennte Liste von URI‑Paaren. Die erste URI jedes Paares ist die URI des Namespaces, die zweite URI ist ein Pfad zum XML‑Schema des Namespaces.<br/>            Wenn auf <see langword=\"null\" /> gesetzt, wird [GmlDriver](/psd/python-net/aspose.gis.formats.gml/gmldriver/) versuchen, schemaLocation aus dem Wurzelelement des Dokuments zu lesen.<br/>            Standard ist <see langword=\"null\" />. |
| simplify_segments | bool | r/w | Bestimmt, ob Punkte, die auf demselben Segment jeder Geometrie liegen, gelöscht werden. Standardwert ist <see langword=\"false\" />. |
| simplify_segments_distance | double | r/w | Bestimmt den Abstand für [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/). Standardwert ist <see langword=\"0\" />. |
| validate_geometries_on_write | bool | r/w | Bestimmt, ob Geometrien validiert werden sollen, wenn sie zur Ebene hinzugefügt werden.<br/>            Wenn auf <see langword=\"true\" /> gesetzt, wird für jede<br/>            Geometrie, die zur Ebene hinzugefügt wird, [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) aufgerufen, und wenn die Validierung fehlschlägt ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) ist <see langword=\"false\" />), wird [GisException](/psd/python-net/aspose.gis/gisexception/) ausgelöst. |
| write_polygons_as_lines | bool | r/w | Bestimmt, ob die Umwandlung von Polygon oder Multipolygon in einen Linestring erlaubt ist. Standardwert ist <see langword=\"false\" />. |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Ein [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/), das auf X‑ und Y‑Koordinaten angewendet wird<br/>            wenn Geometrien zum [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) hinzugefügt werden oder wenn sie aus dem [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) gelesen werden.<br/>            Der Standardwert ist [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Ein [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/), das auf die Z‑Koordinate angewendet wird<br/>            wenn Geometrien zum [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) hinzugefügt werden oder wenn sie aus dem [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) gelesen werden.<br/>            Der Standardwert ist [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: GmlOptions() {#GmlOptions__1}


```
 GmlOptions() 
```

Neue Instanz erstellen.

