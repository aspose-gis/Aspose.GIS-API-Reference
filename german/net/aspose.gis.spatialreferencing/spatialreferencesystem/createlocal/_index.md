---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem‑Methode. Erstellt ein lokales Spatial Reference System"
type: docs
weight: 370
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Erstellt ein lokales Spatial Reference System.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name des Spatial Reference Systems. |
| Datum | LocalDatum | Datum, das im SRS verwendet wird. |
| Einheit | Einheit | Einheit, die im SRS verwendet wird. |
| Achsen | ICollection`1 | Achsen, die im SRS verwendet werden. Müssen nicht leer sein. |
| Bezeichner | Bezeichner | Bezeichner, der dem SRS angehängt wird. Das Anhängen eines Bezeichners ändert keine anderen SRS‑Parameter. Es liegt an Ihnen, die Konsistenz von Bezeichner und SRS‑Parametern sicherzustellen. |

### Rückgabewert

Neues lokales räumliches Referenzsystem.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Es muss mindestens eine Achse geben. |
| InvalidOperationException | *axises* ist leer. |
| ArgumentNullException | Ein beliebiges Argument, außer *identifier*, ist null. |

### Siehe auch

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


