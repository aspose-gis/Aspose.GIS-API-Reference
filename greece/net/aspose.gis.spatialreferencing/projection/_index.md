---
title: "Κλάση Projection"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.Projection κλάση. Αντιπροσωπεύει μια μέθοδο προβολής με παραμέτρους που μετατρέπει το γεωγραφικό μήκος και πλάτος σε x y."
type: docs
weight: 4690
url: /el/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

Αναπαριστά μια μέθοδο προβολής με παραμέτρους, η οποία μετατρέπει (μήκος, πλάτος) σε (x, y).

```csharp
public class Projection : IdentifiableObject
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | Μονάδα που χρησιμοποιείται για γωνιακές παραμέτρους. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | Μονάδα που χρησιμοποιείται για γραμμικές παραμέτρους. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | Λαμβάνει μια επαναληπτική συλλογή ονομάτων παραμέτρων που δίνονται σε αυτήν την προβολή |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | Λαμβάνει την παράμετρο με το καθορισμένο όνομα αυτής της προβολής. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | Καθορίζει αν δύο προβολές είναι ισοδύναμες. Οι ισοδύναμες προβολές αντιστοιχούν (γεωγραφικό μήκος, γεωγραφικό πλάτος) σε (x, y) με τον ίδιο τρόπο. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | Λαμβάνει την παράμετρο με το καθορισμένο όνομα αυτής της προβολής. Εάν δεν υπάρχει τέτοια παράμετρος - επιστρέφει `null`. |

### Δείτε επίσης

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


