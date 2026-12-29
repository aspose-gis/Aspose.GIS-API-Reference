---
title: "Κλάση Ellipsoid"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.Ellipsoid κλάση. Το Ellipsoid αντιπροσωπεύει ένα έλλειψο που προσεγγίζει τη Γη."
type: docs
weight: 4520
url: /el/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

Το έλλειψο αντιπροσωπεύει ένα έλλειψο, το οποίο προσεγγίζει τη Γη.

```csharp
public class Ellipsoid : IdentifiableObject
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | Δημιουργεί νέο Ellipsoid. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Έλλειψο Airy. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | Έλλειψο GRS 1980. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | Έλλειψο WGS 72. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | Έλλειψο WGS 84. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | Αντίστροφη επίπεδωση του έλλειψου. 0 εάν αυτό είναι σφαίρα. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | Εντοπίζει εάν αυτό το έλλειψο είναι σφαίρα. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | Εντοπίζει εάν το έλλειψο είναι έγκυρο: ο ημι-μεγάλος άξονας είναι μεγαλύτερος από 0 και η αντίστροφη επίπεδωση είναι θετική ή ίση με 0. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | Ημι-μεγάλος άξονας του έλλειψου. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | Ημι-μικρός άξονας του έλλειψου. Ισούται με τον ημι-μεγάλο άξονα εάν αυτό είναι σφαίρα. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | Καθορίζει εάν δύο έλλειψη είναι ισοδύναμα. Εάν το έλλειψο A είναι ισοδύναμο με το έλλειψο B, τότε έχουν τον ίδιο ημι-μεγάλο άξονα και την ίδια αντίστροφη επίπεδωση. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | Καθορίζει εάν δύο έλλειψη είναι ισοδύναμα. Εάν το έλλειψο A είναι ισοδύναμο με το έλλειψο B, τότε έχουν τον ίδιο ημι-μεγάλο άξονα και την ίδια αντίστροφη επίπεδωση. |

### Δείτε επίσης

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


