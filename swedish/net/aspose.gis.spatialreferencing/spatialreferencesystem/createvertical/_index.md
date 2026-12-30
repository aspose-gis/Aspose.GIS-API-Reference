---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-metod. Skapa vertikal SRS"
type: docs
weight: 390
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Skapa vertikal SRS.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Namn på SRS. Om `null`. |
| verticalDatum | VerticalDatum | Datum som ska användas i SRS. |
| verticalUnit | Unit | Enhet som ska användas i SRS. Om `null`, kommer [`Meter`](../../unit/meter/) att användas. |
| verticalAxis | Axel | Axel med riktning "upp" eller "ned", som ska användas i SRS. Om `null`, kommer en axel med uppåtriktning att användas. |
| identifierare | Identifierare | Identifierare som kommer att bifogas till SRS. Att bifoga en Identifierare kommer inte att ändra andra SRS‑parametrar. Det är upp till dig att säkerställa konsistens mellan identifierare och SRS‑parametrar. |

### Returvärde

Ny vertikal SRS.

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | *verticalAxis*-riktning är varken upp eller ner. |
| ArgumentNullException | Vissa av de obligatoriska parametrarna är null. |

### Se även

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


