---
title: "Κλάση SpatialReferenceSystem"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystem κλάση. Το σύστημα αναφοράς χώρου αντιστοιχεί συντεταγμένες σε θέσεις στη Γη. Υπάρχουν διαφορετικοί τύποι SRS, δείτε Type. Επιπλέον, εάν ο τύπος του SRS είναι Geographic ή Projected, το SRS μπορεί να είναι σύνθετο ή απλό, δείτε IsCompound"
type: docs
weight: 4700
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

Το σύστημα αναφοράς χώρου αντιστοιχεί συντεταγμένες σε θέσεις στη Γη. Υπάρχουν διαφορετικοί τύποι SRS, δείτε [`Type`](./type/). Επιπλέον, εάν ο τύπος του SRS είναι Geographic ή Projected, το SRS μπορεί να είναι σύνθετο ή απλό, δείτε [`IsCompound`](./iscompound/).

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Χρησιμοποιήστε [`IsCompound`](./iscompound/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Χρησιμοποιήστε [`Type`](./type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Χρησιμοποιήστε [`Type`](./type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Χρησιμοποιήστε [`Type`](./type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Χρησιμοποιήστε [`Type`](./type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Χρησιμοποιήστε [`Type`](./type/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | Επιστρέφει τον αριθμό των διαστάσεων σε αυτό το SRS. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Επιστρέφει το γεωγραφικό datum αυτού του SRS. |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | Καθορίζει εάν αυτό το SRS έχει γεωγραφικό datum. Αυτό ισχύει για κάθε γεωγραφικό, προβολικό και γεωκεντρικό SRS. |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | Επιστρέφει εάν αυτό το SRS έχει πρωτεύον μεσημβρινό. Αυτό ισχύει για κάθε γεωγραφικό, προβολικό και γεωκεντρικό SRS. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Επιστρέφει αν αυτό το SRS είναι σύνθετο (ένωση δύο SRS). Οι ακόλουθοι συνδυασμοί SRS σε σύνθετο SRS θεωρούνται έγκυροι: Geographic SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Geographic. Projected SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Projected. Εάν ο συνδυασμός των SRS διαφέρει, ο τύπος του σύνθετου SRS θα είναι Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Επιστρέφει αν αυτό το SRS είναι απλό (δεν είναι ένωση δύο SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Ίδιο με το [`Validate`](./validate/), αλλά δεν επιστρέφει μήνυμα σφάλματος. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Επιστρέφει το prime meridian αυτού του SRS. |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | Λαμβάνει τον τύπο αυτού του SRS, δείτε το [`SpatialReferenceSystemType`](../spatialreferencesystemtype/). |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | Σύστημα αναφοράς χώρου ETRS 89 (EPSG:4258). |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | Σύστημα αναφοράς χώρου ETRS 89 / ETRS Lambert Azimuthal Equal Area (EPSG:3035). |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | Σύστημα αναφοράς χώρου ETRS 89 / Lambert Conformal Conic (EPSG:3034). |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | Σύστημα αναφοράς χώρου NAD 83 (EPSG:4269). |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | Σύστημα αναφοράς χώρου OSGB 36 (EPSG:4277). |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | Σύστημα αναφοράς χώρου OSGB 36 / British National Grid (EPSG:27700). |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | Σύστημα αναφοράς χώρου Web Mercator (EPSG:3857). |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | Σύστημα αναφοράς χώρου WGS 72 (EPSG:4322). |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | Σύστημα αναφοράς χώρου WGS 84 (EPSG:4326). |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | Δημιουργήστε ένα σύστημα αναφοράς χώρου βασισμένο στον καθορισμένο κωδικό EPSG. |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | Δημιουργεί ένα νέο `SpatialReferenceSystem` βασισμένο σε συμβολοσειρά WKT (Well-Known Text). |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Επιστρέφει την αναπαράσταση αυτού του SRS ως συμβολοσειρά WKT. Η παραγόμενη συμβολοσειρά WKT θα ταιριάζει με την προδιαγραφή OGC 01-009, συνήθως ονομάζεται "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Λάβετε το [`Axis`](../axis/) που περιγράφει τη διάσταση. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Λάβετε το [`Unit`](../unit/) της διάστασης. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Εντοπίζει αν αυτό το SRS είναι ισοδύναμο με άλλο SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Καθορίστε εάν αυτό το SRS είναι έγκυρο. |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | Δημιουργήστε σύνθετο SRS. |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | Δημιουργήστε γεωκεντρικό SRS από προσαρμοσμένες παραμέτρους. |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | Δημιουργήστε γεωγραφικό SRS από προσαρμοσμένες παραμέτρους. |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | Δημιουργήστε τοπικό Σύστημα Αναφοράς Χώρου. |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | Δημιουργήστε προβλεπόμενο SRS από προσαρμοσμένες παραμέτρους. |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | Δημιουργήστε κατακόρυφο SRS. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | Καθορίζει αν δύο SRS είναι ισοδύναμα. Οι ίδιες συντεταγμένες ισοδύναμου SRS αντιστοιχούν στο ίδιο σημείο στη Γη. Ορισμένες παράμετροι του ισοδύναμου SRS μπορούν να διαφέρουν, για παράδειγμα το [`Name`](../identifiableobject/name/). |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | Δημιουργήστε ένα σύστημα αναφοράς χώρου βασισμένο στον καθορισμένο κωδικό EPSG. |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | Δημιουργεί ένα νέο `SpatialReferenceSystem` βασισμένο σε συμβολοσειρά WKT (Well-Known Text). |

### Δείτε επίσης

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


