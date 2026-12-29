---
title: "FileDriver.OpenLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileDriver-methode. Opent de laag voor lezen"
type: docs
weight: 90
url: /nl/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

Opent de laag voor lezen.

```csharp
public VectorLayer OpenLayer(string path)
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
| [GisException](../../gisexception/) | Fout bij het lezen van de feature uit het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan geen vectorlagen openen (zie [`CanOpenLayers`](../canopenlayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Opent de laag voor lezen.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | Fout bij het lezen van de feature uit het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan geen vectorlagen openen (zie [`CanOpenLayers`](../canopenlayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

Opent de laag voor lezen.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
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
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de feature uit het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan geen vectorlagen openen (zie [`CanOpenLayers`](../canopenlayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

Opent de laag voor lezen.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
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
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de feature uit het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan geen vectorlagen openen (zie [`CanOpenLayers`](../canopenlayers/)). |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


