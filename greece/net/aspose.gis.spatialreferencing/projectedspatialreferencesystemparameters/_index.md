---
title: "Κλάση ProjectedSpatialReferenceSystemParameters"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters κλάση. Παράμετροι για τη δημιουργία προβλεπόμενου SRS. Ορισμένες παράμετροι έχουν προεπιλογές. Ορισμένες παράμετροι έχουν λογικές προεπιλογές ώστε να μην χρειάζεται να ορίζετε μόνο αυτές. Εάν ορίσετε `null` σε αυτές τις παραμέτρους, θα χρησιμοποιηθεί μια προεπιλεγμένη τιμή. Τα ProjectionMethodName και Base δεν έχουν προεπιλογές· πρέπει να ορίσετε κάποια μη null τιμή σε αυτές τις ιδιότητες"
type: docs
weight: 4680
url: /el/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Παράμετροι για τη δημιουργία προβλεπόμενου SRS. Ορισμένες παράμετροι έχουν προεπιλογές. Ορισμένες παράμετροι έχουν λογικές προεπιλογές, ώστε να μην χρειάζεται να ορίζετε μόνο αυτές. Εάν ορίσετε `null` σε αυτές τις παραμέτρους, θα χρησιμοποιηθεί μια προεπιλεγμένη τιμή. Τα [`ProjectionMethodName`](./projectionmethodname/) και [`Base`](./base/) δεν έχουν προεπιλογές· πρέπει να ορίσετε κάποια μη null τιμή σε αυτές τις ιδιότητες.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Δημιουργεί νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Σειρά αξόνων. Προεπιλογή είναι XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | Βασικό γεωγραφικό SRS (SRS στο οποίο εφαρμόζεται η προβολή). Πρέπει να ορίσετε αυτήν την ιδιότητα σε μη `null` τιμή για να δημιουργήσετε έγκυρο SRS, αυτή η ιδιότητα δεν έχει προεπιλογή. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Μονάδες που θα χρησιμοποιηθούν σε αυτό το SRS. Η προεπιλογή είναι [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Όνομα του προβλεπόμενου SRS. Η προεπιλογή είναι "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Αναγνωριστικό της μεθόδου προβολής. Δεν υπάρχει προεπιλεγμένη τιμή, μπορείτε να ορίσετε αυτήν την παράμετρο σε μη `null` τιμή, εάν θέλετε να συνδέσετε αναγνωριστικό με την προβολή. Εάν το κάνετε αυτό, εξαρτάται από εσάς να διασφαλίσετε ότι το αναγνωριστικό είναι συνεπές με το όνομα της μεθόδου προβολής (το όνομα της μεθόδου προβολής δεν θα αλλάξει όταν ορίσετε αυτήν την ιδιότητα). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Όνομα της μεθόδου προβολής. Δεν υπάρχει προεπιλογή και ΠΡΕΠΕΙ να ορίσετε αυτήν την παράμετρο σε μη `null` τιμή, καθώς ένα προβλεπόμενο SRS χωρίς όνομα προβολής είναι άχρηστο. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | Άξονας που περιγράφει τη διάσταση X (οριζόντια). Προεπιλογή είναι άξονας με κατεύθυνση ανατολής. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Άξονας που περιγράφει τη διάσταση Y (κατακόρυφη). Προεπιλογή είναι άξονας με κατεύθυνση βορρά. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Προσθέτει παράμετρο προβολής σε αυτό το SRS. Εάν υπάρχει ήδη παράμετρος με αυτό το όνομα, την ενημερώνει. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Λαμβάνει την παράμετρο προβολής με το καθορισμένο όνομα. |

### Δείτε επίσης

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


