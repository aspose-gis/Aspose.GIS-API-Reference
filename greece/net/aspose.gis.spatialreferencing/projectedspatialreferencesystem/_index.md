---
title: "Κλάση ProjectedSpatialReferenceSystem"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystem κλάση. Το Projected SRS είναι αποτέλεσμα εφαρμογής μιας προβολής στο γεωγραφικό SRS. Ένα projected SRS μπορεί να είναι δισδιάστατο ή τρισδιάστατο. Εάν το projected SRS είναι τρισδιάστατο, τότε είναι στην πραγματικότητα ένα σύνθετο SRS δύο διαστάσεων projected SRS και μιας διάστασης vertical SRS."
type: docs
weight: 4670
url: /el/net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---
## ProjectedSpatialReferenceSystem class

Το προβλεπόμενο SRS είναι το αποτέλεσμα της εφαρμογής μιας προβολής σε γεωγραφικό SRS. Ένα προβλεπόμενο SRS μπορεί να είναι δισδιάστατο ή τρισδιάστατο. Εάν το προβλεπόμενο SRS είναι τρισδιάστατο, τότε είναι στην πραγματικότητα ένα σύνθετο SRS ενός δισδιάστατου προβλεπόμενου SRS και ενός μονοδιάστατου κάθετου SRS.

```csharp
public abstract class ProjectedSpatialReferenceSystem : SpatialReferenceSystem
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/angularunit/) { get; } | Μονάδα, που χρησιμοποιείται για γωνιακές τιμές σε αυτό το SRS και για γωνιακές παραμέτρους του [`Projection`](./projection/). Ταιριάζει με τη γωνιακή μονάδα του [`Base`](./base/). |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Χρησιμοποιήστε το [`IsCompound`](../spatialreferencesystem/iscompound/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| [AsProjected](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/asprojected/) { get; } | Επιστρέψτε αυτό. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/axisesorder/) { get; } | Σειρά των αξόνων σε αυτό το SRS. Εάν αυτό το SRS δεν είναι έγκυρο και έχει λανθασμένες κατευθύνσεις αξόνων, επιστρέφεται Invalid. |
| abstract [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/base/) { get; } | Το γεωγραφικό SRS στο οποίο εφαρμόστηκε το [`Projection`](./projection/) για να ληφθεί αυτό το SRS. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/dimensionscount/) { get; } | Επιστρέφει τον αριθμό διαστάσεων σε αυτό το SRS. Για projected SRS αυτό μπορεί να είναι: δύο - εάν πρόκειται για ένα ενιαίο projected SRS. τρία - εάν πρόκειται για σύνθετο SRS, το οποίο αποτελείται από ένα ενιαίο, δισδιάστατο, projected SRS και ένα vertical SRS, που προσθέτει τρίτη διάσταση. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Επιστρέφει το γεωγραφικό datum αυτού του SRS. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasgeographicdatum/) { get; } | Επιστρέφει true, επειδή το projected SRS έχει πάντα prime meridian. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasprimemeridian/) { get; } | Επιστρέφει true, επειδή το projected SRS έχει πάντα prime meridian. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Επιστρέφει αν αυτό το SRS είναι σύνθετο (ένωση δύο SRS). Οι ακόλουθοι συνδυασμοί SRS σε σύνθετο SRS θεωρούνται έγκυροι: Geographic SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Geographic. Projected SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Projected. Εάν ο συνδυασμός των SRS διαφέρει, ο τύπος του σύνθετου SRS θα είναι Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Επιστρέφει αν αυτό το SRS είναι απλό (δεν είναι ένωση δύο SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Ίδιο με το [`Validate`](../spatialreferencesystem/validate/), αλλά δεν επιστρέφει μήνυμα σφάλματος. |
| abstract [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/linearunit/) { get; } | Μονάδα, που χρησιμοποιείται για γραμμικές διαστάσεις σε αυτό το SRS και για γραμμικές παραμέτρους του [`Projection`](./projection/). |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Επιστρέφει το prime meridian αυτού του SRS. |
| abstract [Projection](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/projection/) { get; } | Projection, που εφαρμόστηκε στο [`Base`](./base/) για να ληφθεί αυτό το SRS. |
| [Type](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/type/) { get; } | Επιστρέφει Projected. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Επιστρέφει την αναπαράσταση αυτού του SRS ως συμβολοσειρά WKT. Η παραγόμενη συμβολοσειρά WKT θα ταιριάζει με την προδιαγραφή OGC 01-009, συνήθως ονομάζεται "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Λάβετε το [`Axis`](../axis/) που περιγράφει τη διάσταση. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Λάβετε το [`Unit`](../unit/) της διάστασης. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Εντοπίζει αν αυτό το SRS είναι ισοδύναμο με άλλο SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Καθορίστε εάν αυτό το SRS είναι έγκυρο. |

### Δείτε επίσης

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


