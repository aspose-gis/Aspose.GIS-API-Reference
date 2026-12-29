---
title: "Map.Add"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Map-Methode. Erstellt ein VectorMapLayer mit Standard‑Symbolizer und fügt es der Karte hinzu. Ebenen werden in Hinzufügungsreihenfolge gerendert."
type: docs
weight: 110
url: /de/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Erstellt ein [`VectorMapLayer`](../../vectormaplayer/) mit Standard‑Symbolizer und fügt es der Karte hinzu. Ebenen werden in Hinzufügungsreihenfolge gerendert.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| layer | VectorLayer | Ein Vektorlayer, der durch [`VectorMapLayer`](../../vectormaplayer/) dargestellt wird. |
| keepOpen | Boolean | `true`, um den Vektorlayer nach der Entsorgung des [`Map`](../)-Objekts offen zu lassen; `false`, um den Layer zu entsorgen. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Erstellt und fügt ein [`VectorMapLayer`](../../vectormaplayer/) zur Karte hinzu. Ebenen werden in Hinzufügungsreihenfolge gerendert.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| layer | VectorLayer | Ein Vektorlayer, der durch [`VectorMapLayer`](../../vectormaplayer/) dargestellt wird. |
| symbolizer | VectorSymbolizer | Ein Symbolizer, der für das Rendering verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |
| keepOpen | Boolean | `true`, um den Vektorlayer nach der Entsorgung des [`Map`](../)-Objekts offen zu lassen; `false`, um den Layer zu entsorgen. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Erstellt und fügt ein [`VectorMapLayer`](../../vectormaplayer/) zur Karte hinzu. Ebenen werden in Hinzufügungsreihenfolge gerendert.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| layer | VectorLayer | Ein Vektorlayer, der durch [`VectorMapLayer`](../../vectormaplayer/) dargestellt wird. |
| symbolizer | VectorSymbolizer | Ein Symbolizer, der für das Rendering verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |
| labeling | Labeling | Beschriftung, die zur Kennzeichnung von Features im Layer verwendet wird. Wenn `null`, wird die Standard-[`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) verwendet. |
| keepOpen | Boolean | `true`, um den Layer nach der Entsorgung des [`Map`](../)-Objekts offen zu lassen; andernfalls `false`. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Erstellt und fügt ein [`VectorMapLayer`](../../vectormaplayer/) zur Karte hinzu. Ebenen werden in Hinzufügungsreihenfolge gerendert.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| layer | VectorLayer | Ein Vektorlayer, der durch [`VectorMapLayer`](../../vectormaplayer/) dargestellt wird. |
| symbolizer | VectorSymbolizer | Ein Symbolizer, der für das Rendering verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |
| labeling | Labeling | Beschriftung, die zur Kennzeichnung von Features im Layer verwendet wird. Wenn `null`, wird die Standard-[`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) verwendet. |
| defaultReferenceSystem | SpatialReferenceSystem | Gibt einen Wert für eine Quell‑räumliche Referenz (layer\sequence) an, falls diese fehlt. Standard **null** wird verwendet. |
| keepOpen | Boolean | `true`, um den Layer nach der Entsorgung des [`Map`](../)-Objekts offen zu lassen; andernfalls `false`. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Erstellt und fügt ein [`VectorMapLayer`](../../vectormaplayer/) zur Karte hinzu. Ebenen werden in Hinzufügungsreihenfolge gerendert.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Eine Feature‑Sequenz, die durch [`VectorMapLayer`](../../vectormaplayer/) dargestellt wird. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Feature‑Sequenz ist `null`. |

### Siehe auch

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Erstellt und fügt ein [`VectorMapLayer`](../../vectormaplayer/) zur Karte hinzu. Ebenen werden in Hinzufügungsreihenfolge gerendert.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Eine Feature‑Sequenz, die durch [`VectorMapLayer`](../../vectormaplayer/) dargestellt wird. |
| symbolizer | VectorSymbolizer | Ein Symbolizer, der für das Rendering verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Feature‑Sequenz ist `null`. |

### Siehe auch

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Erstellt und fügt ein [`VectorMapLayer`](../../vectormaplayer/) zur Karte hinzu. Ebenen werden in Hinzufügungsreihenfolge gerendert.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Eine Feature‑Sequenz, die durch [`VectorMapLayer`](../../vectormaplayer/) dargestellt wird. |
| symbolizer | VectorSymbolizer | Ein Symbolizer, der für das Rendern verwendet wird. |
| labeling | Labeling | Beschriftung, die zur Kennzeichnung von Features im Layer verwendet wird. Wenn `null`, wird [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) verwendet. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Feature‑Sequenz ist `null`. |

### Siehe auch

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Fügt der Karte eine Ebene hinzu. Ebenen werden in der Hinzufügungsreihenfolge gerendert.

```csharp
public void Add(MapLayer mapLayer)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| mapLayer | MapLayer | Der hinzuzufügende Layer. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |

### Siehe auch

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Erstellt ein [`RasterMapLayer`](../../rastermaplayer/) mit Standard‑Colorizer und fügt es der Karte hinzu.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| layer | RasterLayer | Ein Vektorlayer, der durch [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) dargestellt wird. |
| colorizer | RasterColorizer | Ein Colorizer, der für das Rendern verwendet wird. Wenn `null`, wird der Standard‑Colorizer verwendet. |
| keepOpen | Boolean | `true`, um den Rasterlayer nach der Entsorgung des [`Map`](../)-Objekts offen zu lassen; `false`, um den Layer zu entsorgen. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


