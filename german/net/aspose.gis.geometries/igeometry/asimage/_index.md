---
title: "IGeometry.AsImage"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Exportiert diese Geometrie in eine Bilddarstellung"
type: docs
weight: 110
url: /de/net/aspose.gis.geometries/igeometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Exportiert diese Geometrie in eine Bilddarstellung.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| outputPath | AbstractPath | Pfad zum Ausgabebild. |
| width | Messung | Breite der Karte. |
| height | Messung | Höhe der Karte. |
| renderer | Renderer | Zu verwendender Renderer. |
| symbolizer | VectorSymbolizer | Ein Symbolizer, der für das Rendering verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Jedes Argument `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [GisException](../../../aspose.gis/gisexception/) | Ein Fehler beim Verarbeiten oder Lesen von GIS-Daten. |
| ArgumentException | Einheit von Breite oder Höhe ist !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Breite oder Höhe ist negativ oder null. |

### Siehe auch

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Exportiert diese Geometrie in eine Bilddarstellung.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| outputPath | String | Pfad zum Ausgabebild. |
| width | Messung | Breite der Karte. |
| height | Messung | Höhe der Karte. |
| renderer | Renderer | Zu verwendender Renderer. |
| symbolizer | VectorSymbolizer | Ein Symbolizer, der für das Rendering verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Jedes Argument `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [GisException](../../../aspose.gis/gisexception/) | Ein Fehler beim Verarbeiten oder Lesen von GIS-Daten. |
| ArgumentException | Einheit von Breite oder Höhe ist !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Breite oder Höhe ist negativ oder null. |

### Siehe auch

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Exportiert diese Geometrie in eine Bilddarstellung.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| width | Messung | Breite der Karte. |
| height | Messung | Höhe der Karte. |
| renderer | Renderer | Zu verwendender Renderer. |
| symbolizer | VectorSymbolizer | Ein Symbolizer, der für das Rendering verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |

### Rückgabewert

Das Bild als Stream

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Jedes Argument `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [GisException](../../../aspose.gis/gisexception/) | Ein Fehler beim Verarbeiten oder Lesen von GIS-Daten. |
| ArgumentException | Einheit von Breite oder Höhe ist !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Breite oder Höhe ist negativ oder null. |

### Siehe auch

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


