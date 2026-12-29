---
title: "FileDriver.OpenDataset"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος FileDriver. Ανοίγει το σύνολο δεδομένων"
type: docs
weight: 80
url: /el/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

Ανοίγει το σύνολο δεδομένων.

```csharp
public Dataset OpenDataset(string path)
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
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει σύνολα δεδομένων (δείτε [`CanOpenDatasets`](../canopendatasets/)). |

### Δείτε επίσης

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

Ανοίγει το σύνολο δεδομένων.

```csharp
public Dataset OpenDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει σύνολα δεδομένων (δείτε [`CanOpenDatasets`](../canopendatasets/)). |

### Δείτε επίσης

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

Ανοίγει το σύνολο δεδομένων.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει σύνολα δεδομένων (δείτε [`CanOpenDatasets`](../canopendatasets/)). |

### Δείτε επίσης

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Ανοίγει το σύνολο δεδομένων.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Ο οδηγός δεν μπορεί να ανοίξει σύνολα δεδομένων (δείτε [`CanOpenDatasets`](../canopendatasets/)). |

### Δείτε επίσης

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


