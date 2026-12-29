---
title: "LineString.AddPoint"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος LineString. Προσθέτει ένα σημείο στο τέλος της γραμμής"
type: docs
weight: 110
url: /el/net/aspose.gis.geometries/linestring/addpoint/
---
## AddPoint(IPoint) {#addpoint}

Προσθέτει ένα σημείο στο τέλος της γραμμής.

```csharp
public void AddPoint(IPoint point)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σημείο | IPoint | Το σημείο προς προσθήκη. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Το όρισμα είναι κενό (το [`IsEmpty`](../../igeometry/isempty/) του είναι `true`). |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) αυτού του γεωμετρικού αντικειμένου και [`SpatialReferenceSystem`](../spatialreferencesystem/) του ορίσματος δεν είναι `null` και δεν είναι ίσα μεταξύ τους. |

### Δείτε επίσης

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double) {#addpoint_1}

Προσθέτει ένα σημείο στο τέλος της γραμμής.

```csharp
public void AddPoint(double x, double y)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| x | Double | Η τιμή για την συντεταγμένη X. |
| y | Double | Η τιμή για τη συντεταγμένη Y. |

### Δείτε επίσης

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double) {#addpoint_2}

Προσθέτει ένα σημείο στο τέλος της γραμμής.

```csharp
public void AddPoint(double x, double y, double z)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| x | Double | Η τιμή για την συντεταγμένη X. |
| y | Double | Η τιμή για τη συντεταγμένη Y. |
| z | Double | Η τιμή για τη συντεταγμένη Z. |

### Δείτε επίσης

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double, double) {#addpoint_3}

Προσθέτει ένα σημείο στο τέλος της γραμμής.

```csharp
public void AddPoint(double x, double y, double z, double m)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| x | Double | Η τιμή για την συντεταγμένη X. |
| y | Double | Η τιμή για τη συντεταγμένη Y. |
| z | Double | Η τιμή για τη συντεταγμένη Z. |
| m | Double | Η τιμή για τη συντεταγμένη M. |

### Δείτε επίσης

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


