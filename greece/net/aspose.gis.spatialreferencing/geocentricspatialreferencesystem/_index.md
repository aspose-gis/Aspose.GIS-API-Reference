---
title: "Κλάση GeocentricSpatialReferenceSystem"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystem κλάση. Το Geocentric SRS είναι τρισδιάστατο καρτεσιανό SRS με προέλευση στο κέντρο της γης."
type: docs
weight: 4540
url: /el/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/
---
## GeocentricSpatialReferenceSystem class

Το γεωκεντρικό SRS είναι τρισδιάστατο καρτεσιανό SRS με αρχή στο κέντρο της Γης.

```csharp
public class GeocentricSpatialReferenceSystem : SpatialReferenceSystem
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Χρησιμοποιήστε το [`IsCompound`](../spatialreferencesystem/iscompound/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| override [AsGeocentric](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/asgeocentric/) { get; } | Επιστρέψτε αυτό. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/axisesorder/) { get; } | Σειρά των αξόνων σε αυτό το SRS. Εάν αυτό το SRS δεν είναι έγκυρο και έχει λανθασμένες κατευθύνσεις αξόνων, επιστρέφεται Invalid. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/dimensionscount/) { get; } | Επιστρέφει 3, επειδή το geocentric SRS είναι πάντα τρισδιάστατο. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/geographicdatum/) { get; } | Επιστρέφει το γεωγραφικό datum αυτού του SRS. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasgeographicdatum/) { get; } | Επιστρέφει `true`, επειδή το geocentric SRS πάντα έχει γεωγραφικό datum. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasprimemeridian/) { get; } | Επιστρέφει `true`, επειδή το geocentric SRS πάντα έχει το πρωτεύον μεσημβρινό. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Επιστρέφει αν αυτό το SRS είναι σύνθετο (ένωση δύο SRS). Οι ακόλουθοι συνδυασμοί SRS σε σύνθετο SRS θεωρούνται έγκυροι: Geographic SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Geographic. Projected SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Projected. Εάν ο συνδυασμός των SRS διαφέρει, ο τύπος του σύνθετου SRS θα είναι Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Επιστρέφει αν αυτό το SRS είναι απλό (δεν είναι ένωση δύο SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Ίδιο με το [`Validate`](../spatialreferencesystem/validate/), αλλά δεν επιστρέφει μήνυμα σφάλματος. |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/linearunit/) { get; } | Μονάδα, που χρησιμοποιείται σε αυτό το SRS. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/primemeridian/) { get; } | Επιστρέφει το πρωτεύον μεσημβρινό αυτού του SRS. |
| override [Type](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/type/) { get; } | Επιστρέφει Geocentric. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Επιστρέφει την αναπαράσταση αυτού του SRS ως συμβολοσειρά WKT. Η παραγόμενη συμβολοσειρά WKT θα ταιριάζει με την προδιαγραφή OGC 01-009, συνήθως ονομάζεται "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getaxis/)(int) | Λάβετε το [`Axis`](../axis/) που περιγράφει τη διάσταση. |
| override [GetUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getunit/)(int) | Λάβετε το [`Unit`](../unit/) της διάστασης. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Εντοπίζει αν αυτό το SRS είναι ισοδύναμο με άλλο SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/validate/)(out string) | Καθορίζει αν αυτό το SRS είναι έγκυρο. Δείτε το [`Validate`](../spatialreferencesystem/validate/) για περιγραφή της εγκυρότητας. |

### Δείτε επίσης

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


