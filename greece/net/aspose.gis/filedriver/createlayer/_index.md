---
title: "FileDriver.CreateLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος FileDriver. Δημιουργεί το επίπεδο και το ανοίγει για προσθήκη"
type: docs
weight: 60
url: /el/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

```csharp
public VectorLayer CreateLayer(string path)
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
| [GisException](../../gisexception/) | Σφάλμα κατά την εγγραφή του χαρακτηριστικού στο αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να δημιουργήσει διανυσματικά επίπεδα (δείτε [`CanCreateLayers`](../cancreatelayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | Σφάλμα κατά την εγγραφή του χαρακτηριστικού στο αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να δημιουργήσει διανυσματικά επίπεδα (δείτε [`CanCreateLayers`](../cancreatelayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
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
| ArgumentNullException | Η διαδρομή είναι `null`. |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| [GisException](../../gisexception/) | Σφάλμα κατά την εγγραφή του χαρακτηριστικού στο αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να δημιουργήσει διανυσματικά επίπεδα (δείτε [`CanCreateLayers`](../cancreatelayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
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
| ArgumentNullException | Η διαδρομή είναι `null`. |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| [GisException](../../gisexception/) | Σφάλμα κατά την εγγραφή του χαρακτηριστικού στο αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να δημιουργήσει διανυσματικά επίπεδα (δείτε [`CanCreateLayers`](../cancreatelayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το αρχείο. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την εγγραφή του χαρακτηριστικού στο αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Το σύστημα αναφοράς χώρου δεν υποστηρίζεται από τον οδηγό. Χρησιμοποιήστε [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) για να ελέγξετε αν το σύστημα αναφοράς χώρου υποστηρίζεται. |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το αρχείο. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την εγγραφή του χαρακτηριστικού στο αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Το σύστημα αναφοράς χώρου δεν υποστηρίζεται από τον οδηγό. Χρησιμοποιήστε [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) για να ελέγξετε αν το σύστημα αναφοράς χώρου υποστηρίζεται. |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το αρχείο. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| [GisException](../../gisexception/) | Σφάλμα κατά την εγγραφή του χαρακτηριστικού στο αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Το σύστημα αναφοράς χώρου δεν υποστηρίζεται από τον οδηγό. Χρησιμοποιήστε [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) για να ελέγξετε αν το σύστημα αναφοράς χώρου υποστηρίζεται. |
| NotSupportedException | Ο οδηγός δεν μπορεί να δημιουργήσει διανυσματικά επίπεδα (δείτε [`CanCreateLayers`](../cancreatelayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το αρχείο. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| [GisException](../../gisexception/) | Σφάλμα κατά την εγγραφή του χαρακτηριστικού στο αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Το σύστημα αναφοράς χώρου δεν υποστηρίζεται από τον οδηγό. Χρησιμοποιήστε [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) για να ελέγξετε αν το σύστημα αναφοράς χώρου υποστηρίζεται. |
| NotSupportedException | Ο οδηγός δεν μπορεί να δημιουργήσει διανυσματικά επίπεδα (δείτε [`CanCreateLayers`](../cancreatelayers/)). |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


