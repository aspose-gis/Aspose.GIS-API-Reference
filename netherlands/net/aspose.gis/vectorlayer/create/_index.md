---
title: "VectorLayer.Create"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorLayer methode. Maakt de laag en opent deze voor het toevoegen van nieuwe features"
type: docs
weight: 10
url: /nl/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

Creëert de laag en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| stuurprogramma | FileDriver | Stuurprogramma om te gebruiken. |

### Retourwaarde

Een alleen-schrijven laag.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

Creëert de laag en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| stuurprogramma | FileDriver | Stuurprogramma om te gebruiken. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een alleen-schrijven laag.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Creëert de laag en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| stuurprogramma | FileDriver | Stuurprogramma om te gebruiken. |

### Retourwaarde

Een alleen-schrijven laag.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Creëert de laag en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| stuurprogramma | FileDriver | Stuurprogramma om te gebruiken. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een alleen-schrijven laag.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het schrijven van de feature naar het bestand. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| stuurprogramma | FileDriver | Stuurprogramma om te gebruiken. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Spatial reference system wordt niet ondersteund door de driver. Gebruik [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) om te controleren of spatial reference system wordt ondersteund. |

### Zie ook

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| stuurprogramma | FileDriver | Stuurprogramma om te gebruiken. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Spatial reference system wordt niet ondersteund door de driver. Gebruik [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) om te controleren of spatial reference system wordt ondersteund. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| stuurprogramma | FileDriver | Stuurprogramma om te gebruiken. |
| opties | DriverOptions | Driver-specifieke opties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Spatial reference system wordt niet ondersteund door de driver. Gebruik [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) om te controleren of spatial reference system wordt ondersteund. |

### Zie ook

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

Maakt de laag aan en opent deze voor toevoegen.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| stuurprogramma | FileDriver | Stuurprogramma om te gebruiken. |
| opties | DriverOptions | Driver-specifieke opties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Spatial reference system wordt niet ondersteund door de driver. Gebruik [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) om te controleren of spatial reference system wordt ondersteund. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


