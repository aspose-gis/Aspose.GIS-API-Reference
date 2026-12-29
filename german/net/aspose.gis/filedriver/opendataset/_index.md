---
title: "FileDriver.OpenDataset"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileDriver-Methode. Öffnet den Datensatz"
type: docs
weight: 80
url: /de/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

Öffnet den Datensatz.

```csharp
public Dataset OpenDataset(string path)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zum Datensatz. |

### Rückgabewert

Eine Instanz von [`Dataset`](../../dataset/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |

### Siehe auch

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

Öffnet den Datensatz.

```csharp
public Dataset OpenDataset(AbstractPath path)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zum Datensatz. |

### Rückgabewert

Eine Instanz von [`Dataset`](../../dataset/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |

### Siehe auch

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

Öffnet den Datensatz.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zum Datensatz. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`Dataset`](../../dataset/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |

### Siehe auch

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Öffnet den Datensatz.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zum Datensatz. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`Dataset`](../../dataset/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |

### Siehe auch

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


