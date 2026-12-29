---
title: "Geometry.FromBinary"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Δημιουργεί μια γεωμετρία από την αναπαράσταση WellKnown Binary της"
type: docs
weight: 470
url: /el/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Δημιουργεί μια γεωμετρία από την αναπαράσταση Well-Known Binary της.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| wkb | Byte[] | Αναπαράσταση Well-Known Binary μιας γεωμετρίας. |

### Τιμή επιστροφής

Μια γεωμετρία που αναπαρίσταται από το όρισμα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι null. |
| NotSupportedException | Το όρισμα αντιπροσωπεύει μια γεωμετρία μη υποστηριζόμενου τύπου. |
| FormatException | Το όρισμα δεν είναι έγκυρο Well-Known Binary. |

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Δημιουργεί μια γεωμετρία από την αναπαράσταση Well-Known Binary της.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| wkb | Byte[] | Αναπαράσταση Well-Known Binary μιας γεωμετρίας. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα Χωρικής Αναφοράς που θα εκχωρηθεί στη γεωμετρία. |

### Τιμή επιστροφής

Μια γεωμετρία που αναπαρίσταται από το όρισμα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι null. |
| NotSupportedException | Το όρισμα αντιπροσωπεύει μια γεωμετρία μη υποστηριζόμενου τύπου. |
| FormatException | Το όρισμα δεν είναι έγκυρο Well-Known Binary. |

## Σχόλια

Εάν υπάρχουν επιπλέον bytes μετά τη γεωμετρία, ρίχνεται μια εξαίρεση FormatException.

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


