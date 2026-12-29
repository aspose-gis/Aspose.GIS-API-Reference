---
title: "IGeometry.GetBuffer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IGeometry μέθοδος. Υπολογίζει μια περιοχή buffer γύρω από αυτή τη γεωμετρία"
type: docs
weight: 200
url: /el/net/aspose.gis.geometries/igeometry/getbuffer/
---
## IGeometry.GetBuffer method

Υπολογίζει μια περιοχή buffer γύρω από αυτή τη γεωμετρία.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| απόσταση | Double | Το πλάτος της περιοχής buffer (σε μονάδες Αναφοράς Χώρου). |
| quadrantSegments | Int32 | Αριθμός τμημάτων που χρησιμοποιούνται για την προσέγγιση μιας καμπυλότητας 90 μοιρών. Όσο μεγαλύτερος είναι αυτός ο αριθμός, τόσο καλύτερη είναι η προσέγγιση των καμπυλών. Η προεπιλογή είναι 30. |

### Τιμή επιστροφής

Μια γεωμετρία που αντιπροσωπεύει όλα τα σημεία που βρίσκονται εντός μιας καθορισμένης απόστασης από αυτή τη γεωμετρία. Ο τύπος του αποτελέσματος είναι είτε [`Null`](../../geometry/null/), είτε [`IPolygon`](../../ipolygon/), είτε [`IMultiPolygon`](../../imultipolygon/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία δεν μπορεί να ολοκληρωθεί. |
| ArgumentOutOfRangeException | Τα Quadrant segments είναι μικρότερα ή ίσα του 0. |

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


