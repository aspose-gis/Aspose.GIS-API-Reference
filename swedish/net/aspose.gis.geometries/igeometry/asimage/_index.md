---
title: "IGeometry.AsImage"
second_title: "Aspose.GIS för .NET API-referens"
description: "IGeometry-metod. Exportera denna geometri till en bildrepresentation"
type: docs
weight: 110
url: /sv/net/aspose.gis.geometries/igeometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Exporterar denna geometri till en bildrepresentation.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| outputPath | AbstractPath | Sökväg till utdata‑bilden. |
| width | Measurement | Bredd på kartan. |
| height | Measurement | Höjd på kartan. |
| renderer | Renderare | Renderare att använda. |
| symbolizer | VectorSymbolizer | En symbolizer att använda för rendering. Om `null` används standard‑symbolizer. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Något argument `null`. |
| IOException | Ett I/O‑fel inträffade. |
| [GisException](../../../aspose.gis/gisexception/) | Ett fel uppstod vid bearbetning eller läsning av GIS‑data. |
| ArgumentException | Enhet för bredd eller höjd är !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Bredd eller höjd är negativ eller noll. |

### Se även

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Exporterar denna geometri till en bildrepresentation.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| outputPath | String | Sökväg till utdata‑bilden. |
| width | Measurement | Bredd på kartan. |
| height | Measurement | Höjd på kartan. |
| renderer | Renderare | Renderare att använda. |
| symbolizer | VectorSymbolizer | En symbolizer att använda för rendering. Om `null` används standard‑symbolizer. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Något argument `null`. |
| IOException | Ett I/O‑fel inträffade. |
| [GisException](../../../aspose.gis/gisexception/) | Ett fel uppstod vid bearbetning eller läsning av GIS‑data. |
| ArgumentException | Enhet för bredd eller höjd är !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Bredd eller höjd är negativ eller noll. |

### Se även

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Exporterar denna geometri till en bildrepresentation.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| width | Measurement | Bredd på kartan. |
| height | Measurement | Höjd på kartan. |
| renderer | Renderare | Renderare att använda. |
| symbolizer | VectorSymbolizer | En symbolizer att använda för rendering. Om `null` används standard‑symbolizer. |

### Returvärde

Bilden som ström

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Något argument `null`. |
| IOException | Ett I/O‑fel inträffade. |
| [GisException](../../../aspose.gis/gisexception/) | Ett fel uppstod vid bearbetning eller läsning av GIS‑data. |
| ArgumentException | Enhet för bredd eller höjd är !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Bredd eller höjd är negativ eller noll. |

### Se även

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


