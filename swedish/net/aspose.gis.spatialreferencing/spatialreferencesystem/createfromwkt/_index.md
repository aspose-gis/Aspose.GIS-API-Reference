---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-metod. Skapar ett nytt SpatialReferenceSystem baserat på WKT WellKnown Text-sträng"
type: docs
weight: 20
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

Skapar ett nytt `SpatialReferenceSystem` baserat på en WKT (Well-Known Text)-sträng.

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| wkt | String | WKT-sträng. |

### Returvärde

Ny `SpatialReferenceSystem`.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| FormatException | Hierarkin av wkt-värden, deras ordning eller typer, är fel. |
| NotSupportedException | WKT-rotnod stöds inte (till exempel är den FITTED_CS). |

### Se även

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


