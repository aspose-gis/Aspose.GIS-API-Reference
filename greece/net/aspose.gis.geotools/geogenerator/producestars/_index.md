---
title: "GeoGenerator.ProduceStars"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος GeoGenerator. Δημιουργεί έναν πίνακα αστεριών, όλα εντός ενός δεδομένου εμβέλειας"
type: docs
weight: 40
url: /el/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

Δημιουργεί έναν πίνακα αστεριών, όλα εντός ενός δεδομένου εύρους.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| rect | Extent | Καθορισμένη περιοχή (δείτε [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | Επιλογές δημιουργίας πολυγώνου (δείτε [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### Τιμή επιστροφής

Πίνακας αστεριών (δείτε την απαρίθμηση του [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Ο αριθμός των αστεριών πρέπει να είναι μεγαλύτερος από ένα. |
| NullReferenceException | Το Extent πρέπει να έχει τιμή (να μην είναι NULL) |
| ArgumentException | Το ελάχιστο και το μέγιστο μήκος πρέπει να είναι διαφορετικά και μεγαλύτερα από 3 |
| ArgumentException | Το μέγιστο μήκος πρέπει να είναι μεγαλύτερο από το ελάχιστο |

### Δείτε επίσης

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


