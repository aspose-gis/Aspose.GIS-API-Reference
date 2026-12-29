---
title: "GdalDriver.CreateLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος GdalDriver. Δημιουργεί ένα στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών"
type: docs
weight: 40
url: /el/net/aspose.gis.formats.gdal/gdaldriver/createlayer/
---
## GdalDriver.CreateLayer method

Δημιουργεί ένα στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το αρχείο. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Το επίπεδο υπάρχει ήδη. |
| NotSupportedException | Το σύστημα αναφοράς χώρου δεν υποστηρίζεται από τον οδηγό. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GdalDriver](../)
* namespace [Aspose.Gis.Formats.GDAL](../../gdaldriver/)
* assembly [Aspose.GIS](../../../)


