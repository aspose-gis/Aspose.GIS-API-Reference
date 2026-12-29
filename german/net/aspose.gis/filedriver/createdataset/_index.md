---
title: "FileDriver.CreateDataset"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileDriver-Methode. Erstellt einen Datensatz"
type: docs
weight: 50
url: /de/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Erstellt einen Datensatz.

```csharp
public Dataset CreateDataset(string path)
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
| [GisException](../../gisexception/) | Fehler beim Erstellen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Datensatz existiert bereits. |

### Siehe auch

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Erstellt einen Datensatz.

```csharp
public Dataset CreateDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | Fehler beim Erstellen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Datensatz existiert bereits. |

### Siehe auch

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Erstellt einen Datensatz.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | Fehler beim Erstellen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Datensatz existiert bereits. |

### Siehe auch

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Erstellt einen Datensatz.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | Fehler beim Erstellen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Datensatz existiert bereits. |

### Siehe auch

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


