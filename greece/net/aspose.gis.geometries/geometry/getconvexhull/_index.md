---
title: "Geometry.GetConvexHull"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Υπολογίζει το convex hull αυτής της γεωμετρίας"
type: docs
weight: 230
url: /el/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Υπολογίζει το κυρτό περίβλημα αυτής της γεωμετρίας.

```csharp
public IGeometry GetConvexHull()
```

### Τιμή επιστροφής

Μια γεωμετρία που αντιπροσωπεύει το convex hull αυτής της γεωμετρίας. Εάν αυτή η γεωμετρία δεν έχει σημεία, το αποτέλεσμα είναι [`Null`](../null/). Εάν έχει μόνο ένα σημείο, το αποτέλεσμα είναι αυτό το σημείο. Εάν έχει μόνο δύο σημεία, το αποτέλεσμα είναι [`ILineString`](../../ilinestring/) με τα σημεία. Εάν έχει τρία ή περισσότερα σημεία, το αποτέλεσμα είναι [`ILinearRing`](../../ilinearring/) που αντιπροσωπεύει ένα convex hull γύρω από όλα τα σημεία των γεωμετριών.

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


