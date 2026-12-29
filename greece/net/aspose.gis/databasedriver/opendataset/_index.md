---
title: "DatabaseDriver.OpenDataset"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος DatabaseDriver. Ανοίγει το σύνολο δεδομένων."
type: docs
weight: 10
url: /el/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

Ανοίγει το σύνολο δεδομένων.

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σύνδεση | IDbConnection | Ανοιχτή σύνδεση στη βάση δεδομένων. |

### Τιμή επιστροφής

Μία παρουσία του [`Dataset`](../../dataset/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η σύνδεση είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του συνόλου δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


