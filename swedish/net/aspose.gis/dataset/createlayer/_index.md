---
title: "Dataset.CreateLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "Dataset-metoden. Skapar ett nytt vektorlager och öppnar det för tillägg"
type: docs
weight: 70
url: /sv/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

Skapar ett nytt vektorlager och öppnar det för tillägg.

```csharp
public virtual VectorLayer CreateLayer()
```

### Returvärde

Ett [`VectorLayer`](../../vectorlayer/) öppnat för skrivning.

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

Skapar ett nytt vektorlager och öppnar det för tillägg.

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Spatialt referenssystem för det nya lagret. |

### Returvärde

Ett [`VectorLayer`](../../vectorlayer/) öppnat för skrivning.

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

Skapar ett nytt vektorlager och öppnar det för tillägg.

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| alternativ | DriverOptions | Öppningsalternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatialt referenssystem för det nya lagret. |

### Returvärde

Ett [`VectorLayer`](../../vectorlayer/) öppnat för skrivning.

### Undantag

| undantag | villkor |
| --- | --- |
| NotSupportedException | Skapande av lager stöds inte för detta dataset. |
| IOException | Ett I/O‑fel inträffade. |
| [GisException](../../gisexception/) | Fel vid skapande av lagret. |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

Skapar ett nytt vektorlager med angivet namn och öppnar det för tillägg.

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Lagrets namn. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatialt referenssystem för det nya lagret. |

### Returvärde

Ett [`VectorLayer`](../../vectorlayer/) öppnat för skrivning.

### Undantag

| undantag | villkor |
| --- | --- |
| NotSupportedException | Skapande av lager stöds inte för detta dataset. |
| IOException | Ett I/O‑fel inträffade. |
| [GisException](../../gisexception/) | Fel vid skapande av lagret. |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Skapar ett nytt vektorlager med angivet namn och öppnar det för tillägg.

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Lagrets namn. |
| alternativ | DriverOptions | Öppningsalternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatialt referenssystem för det nya lagret. |

### Returvärde

Ett [`VectorLayer`](../../vectorlayer/) öppnat för skrivning.

### Undantag

| undantag | villkor |
| --- | --- |
| NotSupportedException | Skapande av lager stöds inte för detta dataset. |
| IOException | Ett I/O‑fel inträffade. |
| [GisException](../../gisexception/) | Fel vid skapande av lagret. |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


