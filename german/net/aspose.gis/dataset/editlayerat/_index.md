---
title: "Dataset.EditLayerAt"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Dataset-Methode. Öffnet die Ebene mit dem angegebenen Namen zum Bearbeiten"
type: docs
weight: 100
url: /de/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

Öffnet den Layer mit dem angegebenen Namen zum Bearbeiten.

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Index | Int32 | Index der zu bearbeitenden Ebene. |
| Optionen | DriverOptions | Optionen öffnen. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem für neue Geometrien. |

### Rückgabewert

Die Ebene wurde zum Bearbeiten geöffnet.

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
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


