---
title: "FileDriver.CreateLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileDriver-methode. Maakt de laag aan en opent deze voor toevoegen"
type: docs
weight: 60
url: /nl/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public VectorLayer CreateLayer(string path)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan vectorlagen niet aanmaken (zie [`CanCreateLayers`](../cancreatelayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan vectorlagen niet aanmaken (zie [`CanCreateLayers`](../cancreatelayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan vectorlagen niet aanmaken (zie [`CanCreateLayers`](../cancreatelayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan vectorlagen niet aanmaken (zie [`CanCreateLayers`](../cancreatelayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Ruimtelijk referentiesysteem wordt niet ondersteund door de driver. Gebruik [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) om te controleren of het ruimtelijk referentiesysteem wordt ondersteund. |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Ruimtelijk referentiesysteem wordt niet ondersteund door de driver. Gebruik [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) om te controleren of het ruimtelijk referentiesysteem wordt ondersteund. |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | DriverOptions | Driver-specifieke opties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Ruimtelijk referentiesysteem wordt niet ondersteund door de driver. Gebruik [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) om te controleren of het ruimtelijk referentiesysteem wordt ondersteund. |
| NotSupportedException | Driver kan vectorlagen niet aanmaken (zie [`CanCreateLayers`](../cancreatelayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | DriverOptions | Driver-specifieke opties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Ruimtelijk referentiesysteem wordt niet ondersteund door de driver. Gebruik [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) om te controleren of het ruimtelijk referentiesysteem wordt ondersteund. |
| NotSupportedException | Driver kan vectorlagen niet aanmaken (zie [`CanCreateLayers`](../cancreatelayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


