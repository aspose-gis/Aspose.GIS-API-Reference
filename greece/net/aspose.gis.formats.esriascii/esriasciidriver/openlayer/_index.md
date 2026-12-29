---
title: "EsriAsciiDriver.OpenLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος EsriAsciiDriver. Ανοίγει το στρώμα για ανάγνωση"
type: docs
weight: 20
url: /el/net/aspose.gis.formats.esriascii/esriasciidriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Ανοίγει το επίπεδο για ανάγνωση.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το αρχείο. |
| επιλογές | RasterDriverOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει επίπεδα raster (δείτε [`CanOpenLayers`](../canopenlayers/)). |

### Δείτε επίσης

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, EsriAsciiOptions) {#openlayer_4}

Ανοίγει ένα στρώμα για ανάγνωση.

```csharp
public RasterLayer OpenLayer(string path, EsriAsciiOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το αρχείο. |
| επιλογές | EsriAsciiOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Δείτε επίσης

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, EsriAsciiOptions) {#openlayer_1}

Ανοίγει ένα στρώμα για ανάγνωση.

```csharp
public RasterLayer OpenLayer(AbstractPath path, EsriAsciiOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το αρχείο. |
| επιλογές | EsriAsciiOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Δείτε επίσης

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)


