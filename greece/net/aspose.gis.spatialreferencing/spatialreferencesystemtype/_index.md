---
title: "Απαρίθμηση SpatialReferenceSystemType"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Αντιπροσωπεύει τον τύπο του συστήματος αναφοράς χώρου"
type: docs
weight: 4720
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Αναπαριστά τον τύπο του συστήματος αναφοράς χώρου.

```csharp
public enum SpatialReferenceSystemType
```

### Τιμές

| Όνομα | Τιμή | Περιγραφή |
| --- | --- | --- |
| Unknown | `0` | Προεπιλεγμένη τιμή. Μπορεί να επιστραφεί από το [`Type`](../spatialreferencesystem/type/) εάν αυτό είναι ένα σύνθετο SRS με μη έγκυρο συνδυασμό των υποκείμενων SRS. Δείτε το [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | Το Geographic SRS βασίζεται σε γωνιακό μήκος και γωνιακό πλάτος. Το Geographic SRS μπορεί να μετατραπεί σε [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) μέσω της μεθόδου [`AsGeographic`](../spatialreferencesystem/asgeographic/). |
| Geocentric | `2` | Το Geocentric SRS είναι τρισδιάστατο καρτεσιανό SRS με προέλευση στο κέντρο της Γης. Το Geocentric SRS μπορεί να μετατραπεί σε [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) μέσω της μεθόδου [`AsGeocentric`](../spatialreferencesystem/asgeocentric/). |
| Projected | `3` | Το Projected SRS βασίζεται σε γραμμικό X και γραμμικό Y. Είναι το αποτέλεσμα της εφαρμογής μιας προβολής σε ένα Geographic SRS. Το Projected SRS μπορεί να μετατραπεί σε [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) μέσω της μεθόδου [`AsProjected`](../spatialreferencesystem/asprojected/). |
| Vertical | `4` | Το Vertical SRS περιγράφει τη γραμμική συντεταγμένη ύψους. Το Vertical SRS μπορεί να μετατραπεί σε [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) μέσω της μεθόδου [`AsVertical`](../spatialreferencesystem/asvertical/). |
| Local | `5` | Το Local SRS συνδέει τις συντεταγμένες με κάποιο αντικείμενο, εκτός από τη Γη. Το Local SRS μπορεί να μετατραπεί σε [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) μέσω της μεθόδου [`AsLocal`](../spatialreferencesystem/aslocal/). |

### Δείτε επίσης

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


