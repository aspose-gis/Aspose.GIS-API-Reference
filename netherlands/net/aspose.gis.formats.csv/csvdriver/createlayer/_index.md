---
title: "CsvDriver.CreateLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "CsvDriver methode. Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten"
type: docs
weight: 50
url: /nl/net/aspose.gis.formats.csv/csvdriver/createlayer/
---
## CreateLayer(string, CsvOptions) {#createlayer_9}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(string path, CsvOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | CsvOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [CsvOptions](../../csvoptions/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, CsvOptions) {#createlayer_3}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(AbstractPath path, CsvOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | CsvOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [CsvOptions](../../csvoptions/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | DriverOptions | Driver-specifieke opties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, CsvOptions, SpatialReferenceSystem) {#createlayer_4}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(AbstractPath path, CsvOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | CsvOptions | Driver-specifieke opties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |
| NotSupportedException | Ruimtelijk referentiesysteem wordt niet ondersteund door de driver. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [CsvOptions](../../csvoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)


