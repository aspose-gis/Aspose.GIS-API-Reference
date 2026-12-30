---
title: "FileDriver.CreateDataset"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileDriver-metod. Skapar en datamängd"
type: docs
weight: 50
url: /sv/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Skapar ett dataset.

```csharp
public Dataset CreateDataset(string path)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till datamängden. |

### Returvärde

En instans av [`Dataset`](../../dataset/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skapande av datamängden. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna datamängder (se [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Datamängden finns redan. |

### Se även

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Skapar ett dataset.

```csharp
public Dataset CreateDataset(AbstractPath path)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till datamängden. |

### Returvärde

En instans av [`Dataset`](../../dataset/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skapande av datamängden. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna datamängder (se [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Datamängden finns redan. |

### Se även

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Skapar ett dataset.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till datamängden. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`Dataset`](../../dataset/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skapande av datamängden. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna datamängder (se [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Datamängden finns redan. |

### Se även

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Skapar ett dataset.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till datamängden. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`Dataset`](../../dataset/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skapande av datamängden. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna datamängder (se [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Datamängden finns redan. |

### Se även

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


