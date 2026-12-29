---
title: "GeoGenerator.ProduceLines"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος GeoGenerator. Δημιουργεί έναν νέο Enumerator ILineString με δεδομένο αριθμό τυχαίων στοιχείων, όλα εντός ενός δεδομένου εύρους"
type: docs
weight: 10
url: /el/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Δημιουργεί έναν νέο ILineString Enumerator με έναν δεδομένο αριθμό τυχαίων στοιχείων, όλα εντός ενός δεδομένου εύρους.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| rect | Extent | Καθορισμένη περιοχή (δείτε [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Επιλογές δημιουργίας γραμμής (see [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Τιμή επιστροφής

Πίνακας γραμμών (see enumeration of [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Ο αριθμός των γραμμών πρέπει να είναι μεγαλύτερος από ένα. |
| NullReferenceException | Το Extent πρέπει να έχει τιμή (να μην είναι NULL) |

### Δείτε επίσης

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


