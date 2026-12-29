---
title: "FileGdbDriver.OpenDataset"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileGdbDriver-Methode. Öffnet den Datensatz"
type: docs
weight: 80
url: /de/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

Öffnet den Datensatz.

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zum Datensatz. |
| Optionen | FileGdbOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`Dataset`](../../../aspose.gis/dataset/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fehler beim Lesen der Ebene aus dem Datensatz. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |

### Siehe auch

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Öffnet den Datensatz.

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zum Datensatz. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`Dataset`](../../../aspose.gis/dataset/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fehler beim Lesen der Ebene aus dem Datensatz. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |

### Siehe auch

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

Öffnet den Datensatz.

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zum Datensatz. |
| Optionen | FileGdbOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`Dataset`](../../../aspose.gis/dataset/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fehler beim Lesen der Ebene aus dem Datensatz. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Datensätze öffnen (siehe [`CanOpenDatasets`](../canopendatasets/)). |

### Siehe auch

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


