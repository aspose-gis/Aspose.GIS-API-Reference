---
title: "Extent.GetTransformed"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Extent μέθοδος. Επιστρέφει νέο εύρος στο καθορισμένο SpatialReferenceSystem που περιέχει αυτό το εύρος."
type: docs
weight: 150
url: /el/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Επιστρέφει νέο εύρος στο καθορισμένο [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) που περιέχει αυτό το εύρος.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) για μετασχηματισμό. |

### Τιμή επιστροφής

Το αποτέλεσμα του μετασχηματισμού αυτού του εύρους στο καθορισμένο SRS.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| NotSupportedException | Ο μετασχηματισμός στο παρεχόμενο SRS δεν υποστηρίζεται. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Ο μετασχηματισμός απέτυχε. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) αυτού του εύρους είναι `null`. |

### Δείτε επίσης

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


