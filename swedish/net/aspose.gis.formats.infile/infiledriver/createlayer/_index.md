---
title: "InFileDriver.CreateLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "InFileDriver metod. Skapar ett lager och öppnar det för att lägga till nya funktioner"
type: docs
weight: 40
url: /sv/net/aspose.gis.formats.infile/infiledriver/createlayer/
---
## CreateLayer(string, InFileOptions) {#createlayer_9}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public VectorLayer CreateLayer(string path, InFileOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | InFileOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [InFileOptions](../../infileoptions/)
* class [InFileDriver](../)
* namespace [Aspose.Gis.Formats.InFile](../../infiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, InFileOptions) {#createlayer_3}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public VectorLayer CreateLayer(AbstractPath path, InFileOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | InFileOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [InFileOptions](../../infileoptions/)
* class [InFileDriver](../)
* namespace [Aspose.Gis.Formats.InFile](../../infiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [InFileDriver](../)
* namespace [Aspose.Gis.Formats.InFile](../../infiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, InFileOptions, SpatialReferenceSystem) {#createlayer_4}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public VectorLayer CreateLayer(AbstractPath path, InFileOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | InFileOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |
| NotSupportedException | Spatial referenssystem stöds inte av drivrutinen. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [InFileOptions](../../infileoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [InFileDriver](../)
* namespace [Aspose.Gis.Formats.InFile](../../infiledriver/)
* assembly [Aspose.GIS](../../../)


