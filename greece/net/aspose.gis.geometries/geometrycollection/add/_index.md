---
title: "GeometryCollection.Add"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "GeometryCollection μέθοδος. Προσθέτει τη συγκεκριμένη γεωμετρία στη συλλογή"
type: docs
weight: 110
url: /el/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

Προσθέτει τη συγκεκριμένη γεωμετρία στη συλλογή.

```csharp
public void Add(IGeometry geometry)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| γεωμετρία | IGeometry | Η γεωμετρία προς προσθήκη. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Η συλλογή δεν δέχεται γεωμετρίες αυτού του τύπου. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) αυτού του γεωμετρικού αντικειμένου και [`SpatialReferenceSystem`](../spatialreferencesystem/) του ορίσματος δεν είναι `null` και δεν είναι ίσα μεταξύ τους. |

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


