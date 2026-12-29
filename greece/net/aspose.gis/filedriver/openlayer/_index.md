---
title: "FileDriver.OpenLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος FileDriver. Ανοίγει το επίπεδο για ανάγνωση"
type: docs
weight: 90
url: /el/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

Ανοίγει το επίπεδο για ανάγνωση.

```csharp
public VectorLayer OpenLayer(string path)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το αρχείο. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του χαρακτηριστικού από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει διανυσματικά επίπεδα (δείτε [`CanOpenLayers`](../canopenlayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Ανοίγει το επίπεδο για ανάγνωση.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το αρχείο. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του χαρακτηριστικού από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει διανυσματικά επίπεδα (δείτε [`CanOpenLayers`](../canopenlayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

Ανοίγει το επίπεδο για ανάγνωση.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το αρχείο. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του χαρακτηριστικού από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει διανυσματικά επίπεδα (δείτε [`CanOpenLayers`](../canopenlayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

Ανοίγει το επίπεδο για ανάγνωση.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το αρχείο. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του χαρακτηριστικού από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει διανυσματικά επίπεδα (δείτε [`CanOpenLayers`](../canopenlayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


