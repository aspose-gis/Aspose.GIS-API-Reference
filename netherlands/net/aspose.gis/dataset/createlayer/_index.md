---
title: "Dataset.CreateLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Dataset-methode. Maakt een nieuwe vectorlaag aan en opent deze voor toevoegen"
type: docs
weight: 70
url: /nl/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

Maakt een nieuwe vectorlaag aan en opent deze voor toevoegen.

```csharp
public virtual VectorLayer CreateLayer()
```

### Retourwaarde

Een [`VectorLayer`](../../vectorlayer/) geopend voor schrijven.

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

Maakt een nieuwe vectorlaag aan en opent deze voor toevoegen.

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem van de nieuwe laag. |

### Retourwaarde

Een [`VectorLayer`](../../vectorlayer/) geopend voor schrijven.

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

Maakt een nieuwe vectorlaag aan en opent deze voor toevoegen.

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| opties | DriverOptions | Openingsopties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem van de nieuwe laag. |

### Retourwaarde

Een [`VectorLayer`](../../vectorlayer/) geopend voor schrijven.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| NotSupportedException | Laagcreatie wordt niet ondersteund voor deze dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| [GisException](../../gisexception/) | Fout bij het aanmaken van de laag. |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

Maakt een nieuwe vectorlaag met opgegeven naam aan en opent deze voor toevoegen.

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van de laag. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem van de nieuwe laag. |

### Retourwaarde

Een [`VectorLayer`](../../vectorlayer/) geopend voor schrijven.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| NotSupportedException | Laagcreatie wordt niet ondersteund voor deze dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| [GisException](../../gisexception/) | Fout bij het aanmaken van de laag. |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Maakt een nieuwe vectorlaag met opgegeven naam aan en opent deze voor toevoegen.

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van de laag. |
| opties | DriverOptions | Openingsopties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem van de nieuwe laag. |

### Retourwaarde

Een [`VectorLayer`](../../vectorlayer/) geopend voor schrijven.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| NotSupportedException | Laagcreatie wordt niet ondersteund voor deze dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| [GisException](../../gisexception/) | Fout bij het aanmaken van de laag. |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


