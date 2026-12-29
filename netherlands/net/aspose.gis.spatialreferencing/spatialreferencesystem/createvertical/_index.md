---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "SpatialReferenceSystem methode. Maak een verticale SRS"
type: docs
weight: 390
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Maak een verticaal SRS aan.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van SRS. Indien `null`. |
| verticalDatum | VerticalDatum | Datum die gebruikt wordt in SRS. |
| verticalUnit | Unit | Eenheid die gebruikt wordt in SRS. Als `null`, wordt [`Meter`](../../unit/meter/) gebruikt. |
| verticalAxis | As | As met de richting "up" of "down", die gebruikt wordt in SRS. Als `null`, wordt een as met omhoogrichting gebruikt. |
| identificatie | Identificatie | Identifier die aan SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS‑parameters. Het is aan jou om de consistentie van de identifier en SRS‑parameters te waarborgen. |

### Retourwaarde

Nieuwe verticale SRS.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | *verticalAxis* richting is niet up of down. |
| ArgumentNullException | Sommige vereiste parameters zijn null. |

### Zie ook

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


