---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "SpatialReferenceSystem-methode. Maakt een nieuwe SpatialReferenceSystem aan op basis van een WKT WellKnown Text‑string"
type: docs
weight: 20
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

Maakt een nieuw `SpatialReferenceSystem` aan op basis van een WKT (Well-Known Text) tekenreeks.

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| wkt | String | WKT‑string. |

### Retourwaarde

Nieuwe `SpatialReferenceSystem`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| FormatException | Hiërarchie van wkt-waarden, hun volgorde of typen, is onjuist. |
| NotSupportedException | WKT‑root‑element wordt niet ondersteund (bijvoorbeeld is het FITTED_CS). |

### Zie ook

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


