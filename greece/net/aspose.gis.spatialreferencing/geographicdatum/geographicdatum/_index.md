---
title: "GeographicDatum.GeographicDatum"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "GeographicDatum κατασκευαστής. Δημιουργεί νέα παρουσία"
type: docs
weight: 10
url: /el/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Δημιουργεί νέα παρουσία.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα αυτού του datum. |
| ellipsoid | Ellipsoid | Ellipsoid αυτού του datum. Δεν μπορεί να είναι null. |
| toWgs84Parameters | BursaWolfParameters | Παράμετροι που μπορούν να δοθούν στον τύπο bursa wolf, για τη μετατροπή συντεταγμένων σε αυτό το datum σε συντεταγμένες στο WGS84 datum. Εάν αυτό το datum είναι κοντά στο WGS84 και δεν απαιτείται μετασχηματισμός, περάστε τις παραμέτρους bursa wolf με όλες τις τιμές ορισμένες στο 0. Εάν είναι null, το ToWgs84 θα οριστεί σε παραμέτρους [`IsNull`](../../bursawolfparameters/isnull/). |
| αναγνωριστικό | Αναγνωριστικό | Αναγνωριστικό αυτού του datum. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | ellipsoid είναι null. |

### Δείτε επίσης

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


