---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem-Methode. Erzeugt ein zusammengesetztes SRS."
type: docs
weight: 340
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Erstellt ein zusammengesetztes SRS.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name des neuen SRS. |
| Kopf | SpatialReferenceSystem | Kopf-SRS des neuen SRS. |
| Schwanz | SpatialReferenceSystem | Schwanz-SRS des neuen SRS. |
| Bezeichner | Bezeichner | Bezeichner, der dem SRS angehängt wird. Das Anhängen eines Bezeichners ändert keine anderen SRS‑Parameter. Es liegt an Ihnen, die Konsistenz von Bezeichner und SRS‑Parametern sicherzustellen. |

### Rückgabewert

Neues zusammengesetztes SRS.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ein beliebiges Argument außer *identifier* ist `null`. |
| InvalidOperationException | *head* oder *tail* sind selbst zusammengesetzte SRS. |

### Siehe auch

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


