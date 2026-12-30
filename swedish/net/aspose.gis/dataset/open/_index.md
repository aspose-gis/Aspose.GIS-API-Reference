---
title: "Dataset.Open"
second_title: "Aspose.GIS för .NET API-referens"
description: "Dataset-metod. Öppnar datasetet"
type: docs
weight: 20
url: /sv/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

Öppnar datasetet.

```csharp
public static Dataset Open(string path, FileDriver driver)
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
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning av datasetet. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

Öppnar datasetet.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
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
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning av datasetet. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

Öppnar datasetet.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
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
| [GisException](../../gisexception/) | Fel vid läsning av datasetet. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

Öppnar datasetet.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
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
| [GisException](../../gisexception/) | Fel vid läsning av datasetet. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

Öppnar datasetet.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| anslutning | IDbConnection | Öppnad anslutning till databasen. |
| drivrutin | DatabaseDriver | Drivrutin att använda. |

### Returvärde

En instans av [`Dataset`](../).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning av datasetet. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


