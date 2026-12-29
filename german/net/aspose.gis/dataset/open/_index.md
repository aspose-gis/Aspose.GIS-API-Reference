---
title: "Dataset.Open"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Dataset-Methode. Öffnet den Datensatz"
type: docs
weight: 20
url: /de/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

Öffnet den Datensatz.

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zum Datensatz. |
| Treiber | FileDriver | Zu verwendender Treiber. |

### Rückgabewert

Eine Instanz von [`Dataset`](../).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

Öffnet den Datensatz.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zum Datensatz. |
| Treiber | FileDriver | Zu verwendender Treiber. |

### Rückgabewert

Eine Instanz von [`Dataset`](../).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

Öffnet den Datensatz.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zum Datensatz. |
| Treiber | FileDriver | Zu verwendender Treiber. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`Dataset`](../).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

Öffnet den Datensatz.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zum Datensatz. |
| Treiber | FileDriver | Zu verwendender Treiber. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`Dataset`](../).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

Öffnet den Datensatz.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Verbindung | IDbConnection | Verbindung zur Datenbank geöffnet. |
| Treiber | DatabaseDriver | Zu verwendender Treiber. |

### Rückgabewert

Eine Instanz von [`Dataset`](../).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


