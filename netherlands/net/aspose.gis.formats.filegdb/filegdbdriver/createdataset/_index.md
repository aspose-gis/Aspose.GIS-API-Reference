---
title: "FileGdbDriver.CreateDataset"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileGdbDriver methode. Maakt een dataset aan"
type: docs
weight: 50
url: /nl/net/aspose.gis.formats.filegdb/filegdbdriver/createdataset/
---
## CreateDataset(string, FileGdbOptions) {#createdataset_5}

Maakt een dataset aan.

```csharp
public Dataset CreateDataset(string path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Fout bij het lezen van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan geen datasets openen (zie [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Dataset bestaat al. |

### Zie ook

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Maakt een dataset aan.

```csharp
public override Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Fout bij het lezen van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan geen datasets openen (zie [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Dataset bestaat al. |

### Zie ook

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, FileGdbOptions) {#createdataset_2}

Maakt een dataset aan.

```csharp
public Dataset CreateDataset(AbstractPath path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Fout bij het lezen van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan geen datasets openen (zie [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Dataset bestaat al. |

### Zie ook

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


