---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "SpatialReferenceSystem-methode. Maak een lokaal Spatial Reference System."
type: docs
weight: 370
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Maak een lokaal Spatial Reference System aan.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van Spatial Reference System. |
| datum | LocalDatum | Datum die gebruikt wordt in SRS. |
| eenheid | Eenheid | Eenheid die gebruikt moet worden in SRS. |
| assen | ICollection`1 | Assen die gebruikt worden in SRS. Moet niet leeg zijn. |
| identificatie | Identificatie | Identifier die aan SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS‑parameters. Het is aan jou om de consistentie van de identifier en SRS‑parameters te waarborgen. |

### Retourwaarde

Nieuw lokaal Spatial Reference System.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Er moet ten minste één as zijn. |
| InvalidOperationException | *assen* is leeg. |
| ArgumentNullException | Elk argument, behalve *identifier*, is null. |

### Zie ook

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


