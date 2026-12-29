---
title: "VectorLayer.NearestTo"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος VectorLayer. Επιστρέφει το κοντινότερο χαρακτηριστικό στη δοθείσα συντεταγμένη"
type: docs
weight: 170
url: /el/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Λαμβάνει το πλησιέστερο χαρακτηριστικό στη δοσμένη συντεταγμένη.

```csharp
public Feature NearestTo(double x, double y)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| x | Double | X της συντεταγμένης. |
| y | Double | Y της συντεταγμένης. |

### Τιμή επιστροφής

Το κοντινότερο χαρακτηριστικό στη δοθείσα συντεταγμένη.

### Δείτε επίσης

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Λαμβάνει το πλησιέστερο χαρακτηριστικό στο δοσμένο σημείο.

```csharp
public Feature NearestTo(IPoint point)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σημείο | IPoint | Το σημείο. |

### Τιμή επιστροφής

Το κοντινότερο χαρακτηριστικό στο δοθέν σημείο.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το Point είναι `null`. |
| ArgumentException | Το Point είναι κενό ή μη έγκυρο. |

### Δείτε επίσης

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


