---
title: "GeoGenerator.ProducePoints"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος GeoGenerator. Δημιουργεί έναν πίνακα σημείων που ανήκουν στην καθορισμένη περιοχή"
type: docs
weight: 20
url: /el/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

Δημιουργεί έναν πίνακα σημείων που ανήκουν στην καθορισμένη περιοχή.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| rect | Extent | Καθορισμένη περιοχή (δείτε [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | Επιλογές δημιουργίας σημείων (δείτε [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### Τιμή επιστροφής

Πίνακας σημείων (δείτε την απαρίθμηση του [`IGeometry`](../../../aspose.gis.geometries/igeometry/)).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Ο αριθμός των σημείων πρέπει να είναι μεγαλύτερος από ένα. |
| NullReferenceException | Το εύρος πρέπει να έχει τιμή (να μην είναι NULL). |

### Δείτε επίσης

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


