---
title: "Dataset.Create"
second_title: "Aspose.GIS för .NET API-referens"
description: "Dataset-metod. Skapar ett dataset"
type: docs
weight: 10
url: /sv/net/aspose.gis/dataset/create/
---
## Create(string, FileDriver) {#create_2}

Skapar ett dataset.

```csharp
public static Dataset Create(string path, FileDriver driver)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till datamängden. |
| drivrutin | FileDriver | Drivrutin att använda. |

### Returvärde

En instans av [`Dataset`](../).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skapande av datasetet. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna dataset. |
| InvalidOperationException | Datamängden finns redan. |

### Se även

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Skapar ett dataset.

```csharp
public static Dataset Create(AbstractPath path, FileDriver driver)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till datamängden. |
| drivrutin | FileDriver | Drivrutin att använda. |

### Returvärde

En instans av [`Dataset`](../).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skapande av datasetet. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna dataset. |
| InvalidOperationException | Datamängden finns redan. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_3}

Skapar ett dataset.

```csharp
public static Dataset Create(string path, FileDriver driver, DriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till datamängden. |
| drivrutin | FileDriver | Drivrutin att använda. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`Dataset`](../).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skapande av datasetet. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna dataset. |
| InvalidOperationException | Datamängden finns redan. |

### Se även

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Skapar ett dataset.

```csharp
public static Dataset Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till datamängden. |
| drivrutin | FileDriver | Drivrutin att använda. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`Dataset`](../).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid skapande av datasetet. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna dataset. |
| InvalidOperationException | Datamängden finns redan. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


