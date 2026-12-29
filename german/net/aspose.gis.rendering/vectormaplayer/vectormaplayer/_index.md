---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorMapLayer-Konstruktor. Erstellt eine neue Instanz mit Standard‑Symbolizer."
type: docs
weight: 10
url: /de/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Erstellt eine neue Instanz mit Standard-Symbolisierer.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Feature-Sequenz. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |

### Siehe auch

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Erstellt eine neue Instanz mit Standard-Symbolisierer.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Feature-Sequenz. |
| symbolizer | VectorSymbolizer | Symbolizer, der zum Rendern der Ebene verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |

### Siehe auch

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Erstellt eine neue Instanz mit Standard-Symbolisierer.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Feature-Sequenz. |
| symbolizer | VectorSymbolizer | Symbolizer, der zum Rendern der Ebene verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |
| labeling | Labeling | Beschriftung, die zur Kennzeichnung von Features im Layer verwendet wird. Wenn `null`, wird die Standard-[`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) verwendet. |
| defaultReferenceSystem | SpatialReferenceSystem | Gibt einen Wert für eine Quell‑räumliche Referenz (layer\sequence) an, falls diese fehlt. Standard **null** wird verwendet. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |

### Siehe auch

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Erstellt eine neue Instanz mit Standard-Symbolisierer.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ebene | VectorLayer | Vektorlayer. |
| keepOpen | Boolean | `true`, um die Ebene nach dem Entsorgen des [`VectorMapLayer`](../)-Objekts offen zu lassen; andernfalls `false`. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Erstellt eine neue Instanz.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ebene | VectorLayer | Vektorlayer. |
| symbolizer | VectorSymbolizer | Symbolizer, der zum Rendern der Ebene verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |
| keepOpen | Boolean | `true`, um die Ebene nach dem Entsorgen des [`VectorMapLayer`](../)-Objekts offen zu lassen; andernfalls `false`. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Erstellt eine neue Instanz.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ebene | VectorLayer | Vektorlayer. |
| symbolizer | VectorSymbolizer | Symbolizer, der zum Rendern der Ebene verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |
| labeling | Labeling | Beschriftung, die zur Kennzeichnung von Features im Layer verwendet wird. Wenn `null`, wird die Standard-[`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) verwendet. |
| keepOpen | Boolean | `true`, um die Ebene nach dem Entsorgen des [`VectorMapLayer`](../)-Objekts offen zu lassen; andernfalls `false`. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Erstellt eine neue Instanz.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ebene | VectorLayer | Vektorlayer. |
| symbolizer | VectorSymbolizer | Symbolizer, der zum Rendern der Ebene verwendet wird. Wenn `null`, wird der Standardsymbolizer verwendet. |
| labeling | Labeling | Beschriftung, die zur Kennzeichnung von Features im Layer verwendet wird. Wenn `null`, wird die Standard-[`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) verwendet. |
| defaultReferenceSystem | SpatialReferenceSystem | Gibt einen Wert für eine Quell‑räumliche Referenz (layer\sequence) an, falls diese fehlt. Standard **null** wird verwendet. |
| keepOpen | Boolean | `true`, um die Ebene nach dem Entsorgen des [`VectorMapLayer`](../)-Objekts offen zu lassen; andernfalls `false`. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


