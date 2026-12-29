---
title: "IGeometry.AsImage"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry method. Exporteer deze geometrie naar een afbeeldingsrepresentatie"
type: docs
weight: 110
url: /nl/net/aspose.gis.geometries/igeometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Exporteer deze geometrie naar een afbeeldingsrepresentatie.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| outputPath | AbstractPath | Pad naar de uitvoerafbeelding. |
| breedte | Meting | Breedte van de kaart. |
| hoogte | Meting | Hoogte van de kaart. |
| renderer | Renderer | Renderer om te gebruiken. |
| symbolizer | VectorSymbolizer | Een symbolizer om te gebruiken voor het renderen. Als `null`, wordt de standaard symbolizer gebruikt. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Elk argument `null`. |
| IOException | Er is een I/O-fout opgetreden. |
| [GisException](../../../aspose.gis/gisexception/) | Een fout tijdens het verwerken of lezen van GIS-gegevens. |
| ArgumentException | Eenheid van breedte of hoogte is !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Breedte of hoogte is negatief of nul. |

### Zie ook

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Exporteer deze geometrie naar een afbeeldingsrepresentatie.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| outputPath | String | Pad naar de uitvoerafbeelding. |
| breedte | Meting | Breedte van de kaart. |
| hoogte | Meting | Hoogte van de kaart. |
| renderer | Renderer | Renderer om te gebruiken. |
| symbolizer | VectorSymbolizer | Een symbolizer om te gebruiken voor het renderen. Als `null`, wordt de standaard symbolizer gebruikt. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Elk argument `null`. |
| IOException | Er is een I/O-fout opgetreden. |
| [GisException](../../../aspose.gis/gisexception/) | Een fout tijdens het verwerken of lezen van GIS-gegevens. |
| ArgumentException | Eenheid van breedte of hoogte is !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Breedte of hoogte is negatief of nul. |

### Zie ook

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Exporteer deze geometrie naar een afbeeldingsrepresentatie.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| breedte | Meting | Breedte van de kaart. |
| hoogte | Meting | Hoogte van de kaart. |
| renderer | Renderer | Renderer om te gebruiken. |
| symbolizer | VectorSymbolizer | Een symbolizer om te gebruiken voor het renderen. Als `null`, wordt de standaard symbolizer gebruikt. |

### Retourwaarde

De afbeelding als stream

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Elk argument `null`. |
| IOException | Er is een I/O-fout opgetreden. |
| [GisException](../../../aspose.gis/gisexception/) | Een fout tijdens het verwerken of lezen van GIS-gegevens. |
| ArgumentException | Eenheid van breedte of hoogte is !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Breedte of hoogte is negatief of nul. |

### Zie ook

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


