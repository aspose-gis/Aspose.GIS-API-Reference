---
title: "Κλάση GeographicSpatialReferenceSystem"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem κλάση. Ένα Geographic SRS είναι ένα SRS που βασίζεται στο γεωγραφικό μήκος και το γεωγραφικό πλάτος. Ένα Geographic SRS μπορεί να είναι δισδιάστατο ή τρισδιάστατο. Αν το geographic SRS είναι τρισδιάστατο, τότε είναι στην πραγματικότητα ένα σύνθετο SRS από δισδιάστατο SRS και κάθετο SRS"
type: docs
weight: 4580
url: /el/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

Ένα γεωγραφικό SRS είναι ένα SRS που βασίζεται στο μήκος και το πλάτος. Ένα γεωγραφικό SRS μπορεί να είναι δισδιάστατο ή τρισδιάστατο. Εάν το γεωγραφικό SRS είναι τρισδιάστατο, τότε είναι στην πραγματικότητα ένα σύνθετο SRS δύο διαστατικών SRS και κάθετου SRS.

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | Μονάδα, χρησιμοποιείται για γωνιακές διαστάσεις, σε αυτό το SRS. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Χρησιμοποιήστε το [`IsCompound`](../spatialreferencesystem/iscompound/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | Επιστρέφει αυτό. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε εάν η μετατροπή είναι δυνατή. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Χρησιμοποιήστε το [`Type`](../spatialreferencesystem/type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | Σειρά των αξόνων σε αυτό το SRS. Εάν αυτό το SRS δεν είναι έγκυρο και έχει λανθασμένες κατευθύνσεις αξόνων, επιστρέφεται Invalid. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | Επιστρέφει τον αριθμό διαστάσεων σε αυτό το SRS. Για geographic SRS αυτό μπορεί να είναι: δύο - εάν πρόκειται για μοναδικό geographic SRS. τρία - εάν πρόκειται για σύνθετο SRS, που αποτελείται από μοναδικό, δισδιάστατο, geographic SRS και κάθετο SRS, που προσθέτει τρίτη διάσταση. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Επιστρέφει το γεωγραφικό datum αυτού του SRS. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | Επιστρέφει `true`, επειδή το geographic SRS έχει πάντα πρωτεύον μεσημβρινό. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | Επιστρέφει `true`, επειδή το geographic SRS έχει πάντα πρωτεύον μεσημβρινό. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Επιστρέφει αν αυτό το SRS είναι σύνθετο (ένωση δύο SRS). Οι ακόλουθοι συνδυασμοί SRS σε σύνθετο SRS θεωρούνται έγκυροι: Geographic SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Geographic. Projected SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Projected. Εάν ο συνδυασμός των SRS διαφέρει, ο τύπος του σύνθετου SRS θα είναι Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Επιστρέφει αν αυτό το SRS είναι απλό (δεν είναι ένωση δύο SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Ίδιο με το [`Validate`](../spatialreferencesystem/validate/), αλλά δεν επιστρέφει μήνυμα σφάλματος. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Επιστρέφει το prime meridian αυτού του SRS. |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Επιστρέφει Geographic. |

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


