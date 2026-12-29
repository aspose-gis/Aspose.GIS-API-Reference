---
title: "GmlDriver.CreateLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος GmlDriver. Δημιουργεί ένα επίπεδο και το ανοίγει για προσθήκη νέων χαρακτηριστικών"
type: docs
weight: 40
url: /el/net/aspose.gis.formats.gml/gmldriver/createlayer/
---
## CreateLayer(string, GmlOptions) {#createlayer_7}

Δημιουργεί ένα στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών.

```csharp
public VectorLayer CreateLayer(string path, GmlOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το αρχείο. |
| επιλογές | GmlOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Το επίπεδο υπάρχει ήδη. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [GmlOptions](../../gmloptions/)
* class [GmlDriver](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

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

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GmlDriver](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, GmlOptions, SpatialReferenceSystem) {#createlayer_8}

Δημιουργεί ένα στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών.

```csharp
public VectorLayer CreateLayer(string path, GmlOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το αρχείο. |
| επιλογές | GmlOptions | Επιλογές ειδικές για τον οδηγό. |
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
* class [GmlOptions](../../gmloptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GmlDriver](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmldriver/)
* assembly [Aspose.GIS](../../../)


