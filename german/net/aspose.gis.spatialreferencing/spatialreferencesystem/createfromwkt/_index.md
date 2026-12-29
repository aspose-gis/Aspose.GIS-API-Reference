---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem‑Methode. Erstellt ein neues SpatialReferenceSystem basierend auf einem WKT‑WellKnown‑Text‑String."
type: docs
weight: 20
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

Erstellt ein neues `SpatialReferenceSystem` basierend auf einem WKT (Well‑Known Text)-String.

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| wkt | String | WKT‑String. |

### Rückgabewert

Neues `SpatialReferenceSystem`.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| FormatException | Hierarchie der wkt-Werte, ihre Reihenfolge oder Typen, ist falsch. |
| NotSupportedException | WKT-Stammelement wird nicht unterstützt (zum Beispiel ist es FITTED_CS). |

### Siehe auch

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


