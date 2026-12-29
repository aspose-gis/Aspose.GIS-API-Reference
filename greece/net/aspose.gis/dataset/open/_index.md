---
title: "Dataset.Open"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Dataset. Ανοίγει το σύνολο δεδομένων"
type: docs
weight: 20
url: /el/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

Ανοίγει το σύνολο δεδομένων.

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το σύνολο δεδομένων. |
| οδηγός | FileDriver | Οδηγός προς χρήση. |

### Τιμή επιστροφής

Μια παρουσία του [`Dataset`](../).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

Ανοίγει το σύνολο δεδομένων.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το σύνολο δεδομένων. |
| οδηγός | FileDriver | Οδηγός προς χρήση. |

### Τιμή επιστροφής

Μια παρουσία του [`Dataset`](../).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

Ανοίγει το σύνολο δεδομένων.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το σύνολο δεδομένων. |
| οδηγός | FileDriver | Οδηγός προς χρήση. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μια παρουσία του [`Dataset`](../).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

Ανοίγει το σύνολο δεδομένων.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το σύνολο δεδομένων. |
| οδηγός | FileDriver | Οδηγός προς χρήση. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μια παρουσία του [`Dataset`](../).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

Ανοίγει το σύνολο δεδομένων.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σύνδεση | IDbConnection | Ανοιχτή σύνδεση στη βάση δεδομένων. |
| οδηγός | DatabaseDriver | Οδηγός προς χρήση. |

### Τιμή επιστροφής

Μια παρουσία του [`Dataset`](../).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


