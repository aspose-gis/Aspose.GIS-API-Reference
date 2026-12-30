---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-metod. Skapa sammansatt SRS"
type: docs
weight: 340
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Skapa sammansatt SRS.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Namn på nytt SRS. |
| head | SpatialReferenceSystem | Huvud SRS för nytt SRS. |
| tail | SpatialReferenceSystem | Svans SRS för ny SRS. |
| identifierare | Identifierare | Identifierare som kommer att bifogas till SRS. Att bifoga en Identifierare kommer inte att ändra andra SRS‑parametrar. Det är upp till dig att säkerställa konsistens mellan identifierare och SRS‑parametrar. |

### Returvärde

Ny sammansatt SRS.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Alla argument förutom *identifier* är `null`. |
| InvalidOperationException | *head* eller *tail* är själva sammansatta SRS. |

### Se även

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


