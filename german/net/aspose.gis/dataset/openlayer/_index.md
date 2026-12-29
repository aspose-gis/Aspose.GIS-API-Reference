---
title: "Dataset.OpenLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Dataset-Methode. Öffnet die Ebene mit dem angegebenen Namen zum Lesen"
type: docs
weight: 130
url: /de/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Öffnet den Layer mit dem angegebenen Namen zum Lesen.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name der zu öffnenden Ebene. |
| Optionen | DriverOptions | Optionen öffnen. |

### Rückgabewert

Die Ebene wurde zum Lesen geöffnet.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Ebene mit angegebenem Namen existiert nicht; Options-Objekt hat einen falschen Typ für diesen Datensatz. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Datensatz. |
| ArgumentNullException | Der Name ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Features aus der Ebene. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


