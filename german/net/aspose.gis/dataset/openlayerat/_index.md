---
title: "Dataset.OpenLayerAt"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Dataset-Methode. Öffnet die Ebene am angegebenen Index zum Lesen"
type: docs
weight: 140
url: /de/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Öffnet den Layer am angegebenen Index zum Lesen.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Index | Int32 | Index der zu öffnenden Ebene. |
| Optionen | DriverOptions | Optionen öffnen. |

### Rückgabewert

Die Ebene wurde zum Lesen geöffnet.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Datensatz. |
| ArgumentOutOfRangeException | Index liegt außerhalb des Bereichs |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Datensatz. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Features aus der Ebene. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


