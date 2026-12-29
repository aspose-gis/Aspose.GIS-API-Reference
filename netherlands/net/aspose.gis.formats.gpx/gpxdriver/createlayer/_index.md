---
title: "GpxDriver.CreateLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GpxDriver methode. Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten"
type: docs
weight: 40
url: /nl/net/aspose.gis.formats.gpx/gpxdriver/createlayer/
---
## CreateLayer(string, GpxOptions) {#createlayer_9}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(string path, GpxOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | GpxOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [GpxOptions](../../gpxoptions/)
* class [GpxDriver](../)
* namespace [Aspose.Gis.Formats.Gpx](../../gpxdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, GpxOptions) {#createlayer_3}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(AbstractPath path, GpxOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | GpxOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GpxOptions](../../gpxoptions/)
* class [GpxDriver](../)
* namespace [Aspose.Gis.Formats.Gpx](../../gpxdriver/)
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
* class [GpxDriver](../)
* namespace [Aspose.Gis.Formats.Gpx](../../gpxdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, GpxOptions, SpatialReferenceSystem) {#createlayer_4}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(AbstractPath path, GpxOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | GpxOptions | Driver-specifieke opties. |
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
* class [GpxOptions](../../gpxoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GpxDriver](../)
* namespace [Aspose.Gis.Formats.Gpx](../../gpxdriver/)
* assembly [Aspose.GIS](../../../)


