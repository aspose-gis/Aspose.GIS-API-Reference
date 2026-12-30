---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-metod. Skapa lokalt Spatial Reference System"
type: docs
weight: 370
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Skapa lokalt Spatial Reference System.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Namn på Spatial Reference System. |
| datum | LocalDatum | Datum som ska användas i SRS. |
| enhet | Enhet | Enhet som ska användas i SRS. |
| axlar | ICollection`1 | Axlar som ska användas i SRS. Måste vara icke tom |
| identifierare | Identifierare | Identifierare som kommer att bifogas till SRS. Att bifoga en Identifierare kommer inte att ändra andra SRS‑parametrar. Det är upp till dig att säkerställa konsistens mellan identifierare och SRS‑parametrar. |

### Returvärde

Nytt lokalt Spatial Reference System.

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Det måste finnas minst en axel. |
| InvalidOperationException | *axlar* är tom. |
| ArgumentNullException | Något argument, förutom *identifier* är null. |

### Se även

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


