---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος IDatabaseEditableDataSource. Σας επιτρέπει να αποθηκεύσετε τις συσσωρευμένες αλλαγές στη βάση δεδομένων"
type: docs
weight: 10
url: /el/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Σας επιτρέπει να αποθηκεύετε τις συσσωρευμένες αλλαγές στη βάση δεδομένων.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| στρώση | VectorLayer | Μία στρώση με τη δυνατότητα παρακολούθησης αλλαγών. |
| σύνδεση | DbConnection | Μια ανοιχτή σύνδεση στη βάση δεδομένων. |
| συναλλαγή | DbTransaction | Συναλλαγή |

### Τιμή επιστροφής

Εργασία

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException |  |

## Σχόλια

Σε περίπτωση που η στρώση δεν έχει τη δυνατότητα παρακολούθησης αλλαγών, θα εξαχθεί η εξαίρεση InvalidOperationException. Εάν η σύνδεση δεν είναι ανοιχτή, θα εξαχθεί η εξαίρεση InvalidOperationException.

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


