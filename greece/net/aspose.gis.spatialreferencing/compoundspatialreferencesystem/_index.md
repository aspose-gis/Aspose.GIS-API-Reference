---
title: "Κλάση CompoundSpatialReferenceSystem"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem. Το Compound SRS ενώνει δύο υποκείμενα SRS, κανένα από τα οποία δεν μπορεί να είναι σύνθετο"
type: docs
weight: 4510
url: /el/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

Το σύνθετο SRS ενώνει δύο υποκείμενα SRS, κανένα από τα οποία δεν μπορεί να είναι σύνθετο.

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | Επιστρέψτε αυτό. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | Επιστρέφει γεωγραφική αναπαράσταση αυτού του SRS. Εάν αυτό το σύνθετο SRS πράγματι αντιπροσωπεύει ένα γεωγραφικό SRS, το αποτέλεσμα θα είναι τρισδιάστατο γεωγραφικό SRS (με διαστάσεις μήκος, πλάτος, ύψος). Διαφορετικά θα ριχθεί μια εξαίρεση. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | Επιστρέφει προβολική αναπαράσταση αυτού του SRS. Εάν αυτό το σύνθετο SRS πράγματι αντιπροσωπεύει ένα προβολικό SRS, το αποτέλεσμα θα είναι τρισδιάστατο προβολικό SRS (με διαστάσεις X, Y, ύψος). Διαφορετικά θα ριχθεί μια εξαίρεση. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | Αριθμός διαστάσεων. Για σύνθετο SRS αυτό είναι το άθροισμα του αριθμού διαστάσεων των υποκείμενων SRS. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | Επιστρέφει το γεωγραφικό datum αυτού του SRS. Εάν και τα δύο [`Head`](./head/) και [`Tail`](./tail/) έχουν γεωγραφικό datum - επιστρέφει το γεωγραφικό datum του head. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | Το Compound SRS έχει γεωγραφικό datum εάν κάποιο από τα υποκείμενα SRS έχει γεωγραφικό datum. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | Το Compound SRS έχει πρωτεύον μεσημβρινό εάν κάποιο από τα υποκείμενα SRS έχει πρωτεύον μεσημβρινό. |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | Πρώτο υποκείμενο SRS. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | Επιστρέφει `true`. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Επιστρέφει αν αυτό το SRS είναι απλό (δεν είναι ένωση δύο SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Ίδιο με το [`Validate`](../spatialreferencesystem/validate/), αλλά δεν επιστρέφει μήνυμα σφάλματος. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | Επιστρέφει το πρωτεύον μεσημβρινό αυτού του SRS. Εάν και τα δύο [`Head`](./head/) και [`Tail`](./tail/) έχουν πρωτεύον μεσημβρινό - επιστρέφει το πρωτεύον μεσημβρινό του head. |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | Δεύτερο υποκείμενο SRS. |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | Τύπος αυτού του Compound SRS. Μπορεί να είναι Geographic εάν αυτό το Compound SRS είναι συνδυασμός γεωγραφικού και κατακόρυφου SRS, ή Projected εάν είναι συνδυασμός προβολικού και κατακόρυφου SRS. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Επιστρέφει την αναπαράσταση αυτού του SRS ως συμβολοσειρά WKT. Η παραγόμενη συμβολοσειρά WKT θα ταιριάζει με την προδιαγραφή OGC 01-009, συνήθως ονομάζεται "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | Λάβετε το [`Axis`](../axis/) που περιγράφει τη διάσταση. |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | Λάβετε το [`Unit`](../unit/) της διάστασης. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Εντοπίζει αν αυτό το SRS είναι ισοδύναμο με άλλο SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | Καθορίζει αν αυτό το SRS είναι έγκυρο. Δείτε το [`Validate`](../spatialreferencesystem/validate/) για περιγραφή της εγκυρότητας. |

### Δείτε επίσης

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


