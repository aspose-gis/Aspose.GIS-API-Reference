---
title: "Κλάση GeographicDatum"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.GeographicDatum κλάση. Το γεωγραφικό datum συνδέει το μήκος και το πλάτος με συγκεκριμένη θέση στη γη."
type: docs
weight: 4570
url: /el/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

Το γεωγραφικό datum συνδέει το μήκος και το πλάτος με συγκεκριμένη θέση στη Γη.

```csharp
public class GeographicDatum : IdentifiableObject
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | Δημιουργεί νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | ETRS 89 datum. |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | NAD 83 datum. |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | OSGB 1936 datum. |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | WGS 72 datum. |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | WGS 84 datum. |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | Έλλειψο, που χρησιμοποιείται σε αυτό το datum για την προσέγγιση της Γης. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | BursaWolfParamters που μπορούν να χρησιμοποιηθούν για τη μετατροπή των συντεταγμένων σε αυτό το datum σε συντεταγμένες στο datum WGS84. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | Καθορίζει αν δύο datums είναι ισοδύναμα. Οι ίδιες συντεταγμένες ισοδύναμων datums αντιστοιχούν στην ίδια θέση στη Γη. Ορισμένες παράμετροι των ισοδύναμων datums μπορούν να διαφέρουν, για παράδειγμα [`Name`](../identifiableobject/name/). |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | Καθορίζει αν δύο datums είναι ισοδύναμα. Οι ίδιες συντεταγμένες ισοδύναμων datums αντιστοιχούν στην ίδια θέση στη Γη. Ορισμένες παράμετροι των ισοδύναμων datums μπορούν να διαφέρουν, για παράδειγμα [`Name`](../identifiableobject/name/). |

### Δείτε επίσης

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


