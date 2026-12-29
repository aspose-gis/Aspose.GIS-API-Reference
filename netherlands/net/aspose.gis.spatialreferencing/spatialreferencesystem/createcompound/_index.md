---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "SpatialReferenceSystem-methode. Maak een samengestelde SRS"
type: docs
weight: 340
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Maak een samengesteld SRS aan.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van nieuwe SRS. |
| kop | SpatialReferenceSystem | Kop-SRS van nieuwe SRS. |
| staart | SpatialReferenceSystem | Staart-SRS van nieuwe SRS. |
| identificatie | Identificatie | Identifier die aan SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS‑parameters. Het is aan jou om de consistentie van de identifier en SRS‑parameters te waarborgen. |

### Retourwaarde

Nieuwe samengestelde SRS.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Elk argument behalve *identifier* is `null`. |
| InvalidOperationException | *head* of *tail* zijn zelf samengestelde SRS. |

### Zie ook

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


