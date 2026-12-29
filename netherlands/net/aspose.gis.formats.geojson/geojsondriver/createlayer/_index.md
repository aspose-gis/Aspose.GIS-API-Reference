---
title: "GeoJsonDriver.CreateLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeoJsonDriver method. Maakt een laag aan en opent deze voor het toevoegen van nieuwe features"
type: docs
weight: 40
url: /nl/net/aspose.gis.formats.geojson/geojsondriver/createlayer/
---
## CreateLayer(string, GeoJsonOptions) {#createlayer_9}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(string path, GeoJsonOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | GeoJsonOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [GeoJsonOptions](../../geojsonoptions/)
* class [GeoJsonDriver](../)
* namespace [Aspose.Gis.Formats.GeoJson](../../geojsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, GeoJsonOptions) {#createlayer_3}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(AbstractPath path, GeoJsonOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | GeoJsonOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoJsonOptions](../../geojsonoptions/)
* class [GeoJsonDriver](../)
* namespace [Aspose.Gis.Formats.GeoJson](../../geojsondriver/)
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
* class [GeoJsonDriver](../)
* namespace [Aspose.Gis.Formats.GeoJson](../../geojsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, GeoJsonOptions, SpatialReferenceSystem) {#createlayer_4}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(AbstractPath path, GeoJsonOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | GeoJsonOptions | Driver-specifieke opties. |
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
* class [GeoJsonOptions](../../geojsonoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GeoJsonDriver](../)
* namespace [Aspose.Gis.Formats.GeoJson](../../geojsondriver/)
* assembly [Aspose.GIS](../../../)


