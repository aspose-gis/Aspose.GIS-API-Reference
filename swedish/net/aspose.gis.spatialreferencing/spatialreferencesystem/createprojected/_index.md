---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-metod. Skapa projicerat SRS från anpassade parametrar"
type: docs
weight: 380
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Skapa projicerad SRS från anpassade parametrar.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| parametrar | ProjectedSpatialReferenceSystemParameters | Parametrar att skapa från. |
| identifierare | Identifierare | Identifierare som kommer att bifogas till SRS. Att bifoga en Identifierare kommer inte att ändra andra SRS‑parametrar. Det är upp till dig att säkerställa konsistens mellan identifierare och SRS‑parametrar. |

### Returvärde

Nytt projicerat SRS.

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Bas-SRS i parametrar är `null`. Projektionmetod i parametrar är `null`. |

### Se även

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


