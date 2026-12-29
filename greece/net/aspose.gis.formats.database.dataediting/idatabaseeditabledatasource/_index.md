---
title: "Διεπαφή IDatabaseEditableDataSource"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource διεπαφή. Το αντικείμενο που υλοποιεί αυτή τη διεπαφή έχει τη δυνατότητα να δέχεται ένα στρώμα με δυνατότητα παρακολούθησης αλλαγών και αποθήκευσης τους στη βάση δεδομένων."
type: docs
weight: 1720
url: /el/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

Το αντικείμενο που υλοποιεί αυτή τη διεπαφή έχει τη δυνατότητα να δέχεται ένα επίπεδο με τη δυνατότητα παρακολούθησης αλλαγών και αποθήκευσης τους στη βάση δεδομένων.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Σας επιτρέπει να αποθηκεύετε τις συσσωρευμένες αλλαγές στη βάση δεδομένων. |

## Σχόλια

Για να λάβετε ένα παρακολουθήσιμο στρώμα, χρειάζεται να καλέσετε το [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) κατά τη διαμόρφωση της πηγής δεδομένων και, στη συνέχεια, να ανακτήσετε το στρώμα μέσω του [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/).

### Δείτε επίσης

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


