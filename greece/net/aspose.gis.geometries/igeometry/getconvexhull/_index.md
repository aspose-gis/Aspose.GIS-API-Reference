---
title: "IGeometry.GetConvexHull"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IGeometry μέθοδος. Υπολογίζει το κυρτό περίβλημα (convex hull) αυτής της γεωμετρίας"
type: docs
weight: 220
url: /el/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Υπολογίζει το κυρτό περίβλημα αυτής της γεωμετρίας.

```csharp
public IGeometry GetConvexHull()
```

### Τιμή επιστροφής

Μια γεωμετρία που αντιπροσωπεύει το κυρτό περίβλημα (convex hull) αυτής της γεωμετρίας. Αν αυτή η γεωμετρία δεν έχει σημεία, το αποτέλεσμα είναι [`Null`](../../geometry/null/). Αν έχει μόνο ένα σημείο, το αποτέλεσμα είναι αυτό το σημείο. Αν έχει μόνο δύο σημεία, το αποτέλεσμα είναι [`ILineString`](../../ilinestring/) με τα σημεία. Αν έχει τρία ή περισσότερα σημεία, το αποτέλεσμα είναι [`ILinearRing`](../../ilinearring/) που αντιπροσωπεύει ένα κυρτό περίβλημα γύρω από όλα τα σημεία των γεωμετριών.

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


