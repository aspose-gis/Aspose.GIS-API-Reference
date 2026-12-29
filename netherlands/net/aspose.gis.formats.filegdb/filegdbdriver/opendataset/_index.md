---
title: "FileGdbDriver.OpenDataset"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileGdbDriver-methode. Opent de dataset"
type: docs
weight: 80
url: /nl/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

Opent de dataset.

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar de dataset. |
| opties | FileGdbOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`Dataset`](../../../aspose.gis/dataset/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fout bij het lezen van de laag uit de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |

### Zie ook

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Opent de dataset.

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar de dataset. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`Dataset`](../../../aspose.gis/dataset/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fout bij het lezen van de laag uit de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |

### Zie ook

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

Opent de dataset.

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar de dataset. |
| opties | FileGdbOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`Dataset`](../../../aspose.gis/dataset/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fout bij het lezen van de laag uit de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan datasets niet openen (zie [`CanOpenDatasets`](../canopendatasets/)). |

### Zie ook

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


