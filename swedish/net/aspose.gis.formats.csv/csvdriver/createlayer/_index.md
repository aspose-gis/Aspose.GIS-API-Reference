---
title: "CsvDriver.CreateLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "CsvDriver-metod. Skapar ett lager och öppnar det för att lägga till nya features"
type: docs
weight: 50
url: /sv/net/aspose.gis.formats.csv/csvdriver/createlayer/
---
## CreateLayer(string, CsvOptions) {#createlayer_9}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public VectorLayer CreateLayer(string path, CsvOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | CsvOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [CsvOptions](../../csvoptions/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, CsvOptions) {#createlayer_3}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public VectorLayer CreateLayer(AbstractPath path, CsvOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | CsvOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [CsvOptions](../../csvoptions/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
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
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, CsvOptions, SpatialReferenceSystem) {#createlayer_4}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public VectorLayer CreateLayer(AbstractPath path, CsvOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | CsvOptions | Drivrutinsspecifika alternativ. |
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
* class [CsvOptions](../../csvoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)


