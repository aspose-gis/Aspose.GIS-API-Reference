---
title: "FileDriver.CreateLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileDriver-metod. Skapar lagret och öppnar det för tillägg."
type: docs
weight: 60
url: /sv/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Skapar lagret och öppnar det för tillägg.

```csharp
public VectorLayer CreateLayer(string path)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte skapa vektorlager (se [`CanCreateLayers`](../cancreatelayers/)). |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Skapar lagret och öppnar det för tillägg.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte skapa vektorlager (se [`CanCreateLayers`](../cancreatelayers/)). |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Skapar lagret och öppnar det för tillägg.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte skapa vektorlager (se [`CanCreateLayers`](../cancreatelayers/)). |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Skapar lagret och öppnar det för tillägg.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte skapa vektorlager (se [`CanCreateLayers`](../cancreatelayers/)). |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Skapar lagret och öppnar det för tillägg.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet stöds inte av drivrutinen. Använd [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) för att kontrollera om det rumsliga referenssystemet stöds. |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Skapar lagret och öppnar det för tillägg.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet stöds inte av drivrutinen. Använd [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) för att kontrollera om det rumsliga referenssystemet stöds. |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Skapar lagret och öppnar det för tillägg.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet stöds inte av drivrutinen. Använd [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) för att kontrollera om det rumsliga referenssystemet stöds. |
| NotSupportedException | Drivrutin kan inte skapa vektorlager (se [`CanCreateLayers`](../cancreatelayers/)). |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Skapar lagret och öppnar det för tillägg.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet stöds inte av drivrutinen. Använd [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) för att kontrollera om det rumsliga referenssystemet stöds. |
| NotSupportedException | Drivrutin kan inte skapa vektorlager (se [`CanCreateLayers`](../cancreatelayers/)). |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


