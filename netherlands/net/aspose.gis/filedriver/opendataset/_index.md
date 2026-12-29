---
title: "FileDriver.OpenDataset"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileDriver-methode. Opent de dataset"
type: docs
weight: 80
url: /nl/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

Opent de dataset.

```csharp
public Dataset OpenDataset(string path)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar de dataset. |

### Retourwaarde

Een instantie van [`Dataset`](../../dataset/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |

### Zie ook

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

Opent de dataset.

```csharp
public Dataset OpenDataset(AbstractPath path)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar de dataset. |

### Retourwaarde

Een instantie van [`Dataset`](../../dataset/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |

### Zie ook

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

Opent de dataset.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar de dataset. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`Dataset`](../../dataset/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |

### Zie ook

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Opent de dataset.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar de dataset. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`Dataset`](../../dataset/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |

### Zie ook

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


