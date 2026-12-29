---
title: "GeoGenerator.ProducePolygons"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος GeoGenerator. Δημιουργεί έναν νέο Enumerator IPolygon με δεδομένο αριθμό τυχαίων στοιχείων, όλα εντός ενός δεδομένου εύρους"
type: docs
weight: 30
url: /el/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Δημιουργεί έναν νέο IPolygon Enumerator με έναν δεδομένο αριθμό τυχαίων στοιχείων, όλα εντός ενός δεδομένου εύρους.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| rect | Extent | Καθορισμένη περιοχή (δείτε [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Επιλογές δημιουργίας πολυγώνου (see [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Τιμή επιστροφής

Πίνακας πολυγώνων (see enumeration of [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Ο αριθμός των πολυγώνων πρέπει να είναι μεγαλύτερος από ένα. |
| NullReferenceException | Το Extent πρέπει να έχει τιμή (να μην είναι NULL) |
| ArgumentException | Το ελάχιστο και το μέγιστο μήκος πρέπει να είναι διαφορετικά και μεγαλύτερα από 0 |
| ArgumentException | Το μέγιστο μήκος πρέπει να είναι μεγαλύτερο από το ελάχιστο |

### Δείτε επίσης

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


