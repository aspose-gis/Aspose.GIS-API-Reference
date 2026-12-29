---
title: "FileDriver.CreateDataset"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος FileDriver. Δημιουργεί ένα σύνολο δεδομένων"
type: docs
weight: 50
url: /el/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Δημιουργεί ένα σύνολο δεδομένων.

```csharp
public Dataset CreateDataset(string path)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το σύνολο δεδομένων. |

### Τιμή επιστροφής

Μία παρουσία του [`Dataset`](../../dataset/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά τη δημιουργία του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει σύνολα δεδομένων (δείτε [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Το σύνολο δεδομένων υπάρχει ήδη. |

### Δείτε επίσης

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Δημιουργεί ένα σύνολο δεδομένων.

```csharp
public Dataset CreateDataset(AbstractPath path)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το σύνολο δεδομένων. |

### Τιμή επιστροφής

Μία παρουσία του [`Dataset`](../../dataset/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά τη δημιουργία του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει σύνολα δεδομένων (δείτε [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Το σύνολο δεδομένων υπάρχει ήδη. |

### Δείτε επίσης

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Δημιουργεί ένα σύνολο δεδομένων.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το σύνολο δεδομένων. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`Dataset`](../../dataset/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά τη δημιουργία του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει σύνολα δεδομένων (δείτε [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Το σύνολο δεδομένων υπάρχει ήδη. |

### Δείτε επίσης

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Δημιουργεί ένα σύνολο δεδομένων.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το σύνολο δεδομένων. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`Dataset`](../../dataset/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά τη δημιουργία του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει σύνολα δεδομένων (δείτε [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Το σύνολο δεδομένων υπάρχει ήδη. |

### Δείτε επίσης

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


