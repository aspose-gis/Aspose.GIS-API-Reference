---
title: "VectorLayer.Item"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayer-Eigenschaft. Gibt das Feature am angegebenen Index zurück"
type: docs
weight: 70
url: /de/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Gibt das [`Feature`](../../feature/) am angegebenen Index zurück.

```csharp
public virtual Feature this[int index] { get; }
```

| Parameter | Beschreibung |
| --- | --- |
| Index | Der Index des Features. |

### Property Value

Das [`Feature`](../../feature/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | wird ausgelöst, wenn die Ebene schreibgeschützt geöffnet wird. |
| ArgumentOutOfRangeException | Index liegt außerhalb des gültigen Bereichs. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Features aus der Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


