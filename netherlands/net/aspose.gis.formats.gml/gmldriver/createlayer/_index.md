---
title: "GmlDriver.CreateLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GmlDriver methode. Maakt een laag aan en opent deze voor het toevoegen van nieuwe features"
type: docs
weight: 40
url: /nl/net/aspose.gis.formats.gml/gmldriver/createlayer/
---
## CreateLayer(string, GmlOptions) {#createlayer_7}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(string path, GmlOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | GmlOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [GmlOptions](../../gmloptions/)
* class [GmlDriver](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmldriver/)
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
* class [GmlDriver](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, GmlOptions, SpatialReferenceSystem) {#createlayer_8}

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public VectorLayer CreateLayer(string path, GmlOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | GmlOptions | Driver-specifieke opties. |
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
* class [GmlOptions](../../gmloptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GmlDriver](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmldriver/)
* assembly [Aspose.GIS](../../../)


