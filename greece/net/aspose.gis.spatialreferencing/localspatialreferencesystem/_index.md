---
title: "Κλάση LocalSpatialReferenceSystem"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.LocalSpatialReferenceSystem κλάση. Το Local SRS σχετίζει συντεταγμένες με κάποιο αντικείμενο που δεν είναι η γη."
type: docs
weight: 4630
url: /el/net/aspose.gis.spatialreferencing/localspatialreferencesystem/
---
## LocalSpatialReferenceSystem class

Το τοπικό SRS σχετίζεται με συντεταγμένες κάποιου αντικειμένου, όχι της Γης.

```csharp
public class LocalSpatialReferenceSystem : SpatialReferenceSystem
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Χρησιμοποιήστε το [`IsCompound`](../spatialreferencesystem/iscompound/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| override [AsLocal](../../aspose.gis.spatialreferencing/localspatialreferencesystem/aslocal/) { get; } | Επιστρέψτε αυτό. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/localspatialreferencesystem/dimensionscount/) { get; } | Αριθμός διαστάσεων σε αυτό το SRS. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/geographicdatum/) { get; } | Παράγει InvalidOperationException, επειδή το Local SRS δεν έχει γεωγραφικό datum. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasgeographicdatum/) { get; } | Επιστρέφει `false`, επειδή το Local SRS δεν έχει γεωγραφικό datum. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasprimemeridian/) { get; } | Επιστρέφει `false`, επειδή το Local SRS δεν έχει πρωτεύον μεσημβρινό. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Επιστρέφει αν αυτό το SRS είναι σύνθετο (ένωση δύο SRS). Οι ακόλουθοι συνδυασμοί SRS σε σύνθετο SRS θεωρούνται έγκυροι: Geographic SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Geographic. Projected SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Projected. Εάν ο συνδυασμός των SRS διαφέρει, ο τύπος του σύνθετου SRS θα είναι Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Επιστρέφει αν αυτό το SRS είναι απλό (δεν είναι ένωση δύο SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Ίδιο με το [`Validate`](../spatialreferencesystem/validate/), αλλά δεν επιστρέφει μήνυμα σφάλματος. |
| [LocalDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/localdatum/) { get; } | Datum, που περιγράφει τη μέθοδο μέτρησης. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/primemeridian/) { get; } | Παράγει InvalidOperationException, επειδή το Local SRS δεν έχει πρωτεύον μεσημβρινό. |
| override [Type](../../aspose.gis.spatialreferencing/localspatialreferencesystem/type/) { get; } | Επιστρέφει Local. |
| [Unit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/unit/) { get; } | Μονάδα αυτού του SRS. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Επιστρέφει την αναπαράσταση αυτού του SRS ως συμβολοσειρά WKT. Η παραγόμενη συμβολοσειρά WKT θα ταιριάζει με την προδιαγραφή OGC 01-009, συνήθως ονομάζεται "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getaxis/)(int) | Λάβετε το [`Axis`](../axis/) που περιγράφει τη διάσταση. |
| override [GetUnit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getunit/)(int) | Λάβετε [`Unit`](./unit/) της διάστασης. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/localspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Εντοπίζει αν αυτό το SRS είναι ισοδύναμο με άλλο SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/localspatialreferencesystem/validate/)(out string) | Καθορίζει αν αυτό το SRS είναι έγκυρο. Δείτε το [`Validate`](../spatialreferencesystem/validate/) για περιγραφή της εγκυρότητας. |

### Δείτε επίσης

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


