---
title: "FileDriver.CreateDataset"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileDriver-methode. Maakt een dataset aan"
type: docs
weight: 50
url: /nl/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Maakt een dataset aan.

```csharp
public Dataset CreateDataset(string path)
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
| [GisException](../../gisexception/) | Fout bij het aanmaken van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Dataset bestaat al. |

### Zie ook

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Maakt een dataset aan.

```csharp
public Dataset CreateDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | Fout bij het aanmaken van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Dataset bestaat al. |

### Zie ook

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Maakt een dataset aan.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | Fout bij het aanmaken van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Dataset bestaat al. |

### Zie ook

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Maakt een dataset aan.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | Fout bij het aanmaken van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Dataset bestaat al. |

### Zie ook

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


