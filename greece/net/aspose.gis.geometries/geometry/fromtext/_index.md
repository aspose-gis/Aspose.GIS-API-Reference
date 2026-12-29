---
title: "Geometry.FromText"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Δημιουργεί μια γεωμετρία από την αναπαράσταση WellKnown Text της."
type: docs
weight: 480
url: /el/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Δημιουργεί μια γεωμετρία από την αναπαράσταση Well-Known Text της.

```csharp
public static IGeometry FromText(string wkt)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| wkt | String | Αναπαράσταση Well-Known Text μιας γεωμετρίας. |

### Τιμή επιστροφής

Μια γεωμετρία που αναπαρίσταται από το όρισμα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι null. |
| NotSupportedException | Το όρισμα αντιπροσωπεύει μια γεωμετρία μη υποστηριζόμενου τύπου. |
| FormatException | Το όρισμα δεν είναι έγκυρο Well-Known Text. |

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Δημιουργεί μια γεωμετρία από την αναπαράσταση Well-Known Text της.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| wkt | String | Αναπαράσταση Well-Known Text μιας γεωμετρίας. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα Χωρικής Αναφοράς που θα εκχωρηθεί στη γεωμετρία. |

### Τιμή επιστροφής

Μια γεωμετρία που αναπαρίσταται από το όρισμα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι null. |
| NotSupportedException | Το όρισμα αντιπροσωπεύει μια γεωμετρία μη υποστηριζόμενου τύπου. |
| FormatException | Το όρισμα δεν είναι έγκυρο Well-Known Text. |

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


