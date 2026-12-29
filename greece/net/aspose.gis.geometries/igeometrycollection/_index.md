---
title: "Διεπαφή IGeometryCollection"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Διεπαφή Aspose.Gis.Geometries.IGeometryCollection. Ένα IGeometryCollection είναι ένα IGeometry που είναι μια συλλογή ενός ή περισσότερων γεωμετριών."
type: docs
weight: 2790
url: /el/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

Ένα `IGeometryCollection` είναι ένα [`IGeometry`](../igeometry/) που είναι μια συλλογή ενός ή περισσότερων γεωμετριών.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Επιστρέφει τον αριθμό των γεωμετριών σε αυτή τη συλλογή. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Επιστρέφει ένα [`IGeometry`](../igeometry/) στον καθορισμένο δείκτη. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Βρίσκει ένα σημείο που είναι εγγυημένα πάνω σε μία από τις επιφάνειες σε αυτή τη συλλογή. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Λαμβάνει πολύγωνα που αναπαρίστανται ως γραμμές αυτής της γεωμετρίας. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Λαμβάνει ένα επεξεργάσιμο αντίγραφο αυτής της γεωμετρίας. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη `tolerance`. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την καθορισμένη `tolerance`. |

### Δείτε επίσης

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


