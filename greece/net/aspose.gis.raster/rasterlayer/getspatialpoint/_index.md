---
title: "RasterLayer.GetSpatialPoint"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος RasterLayer. Μετατρέπει τη συγκεκριμένη στήλη και γραμμή σε χωρική συντεταγμένη"
type: docs
weight: 150
url: /el/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

Μετατρέπει τη συγκεκριμένη στήλη και γραμμή σε χωρική συντεταγμένη.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| cellX | Int32 | Η τιμή για τη στήλη (συντεταγμένη x). Η αρίθμηση ξεκινά από το 0. |
| cellY | Int32 | Η τιμή για τη γραμμή (συντεταγμένη y). Η αρίθμηση ξεκινά από το 0. |

### Τιμή επιστροφής

Επιστρέφει τη συντεταγμένη x του επάνω αριστερού γωνίου δεδομένης μιας στήλης και γραμμής.

## Σχόλια

Εάν οποιαδήποτε παράμετρος περαστεί εκτός του εύρους της αντίστοιχης διάστασης του raster, θα επιστρέψει συντεταγμένες εκτός του raster, υποθέτοντας ότι το πλέγμα του raster ισχύει εκτός των ορίων του raster.

### Δείτε επίσης

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


