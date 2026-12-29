---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IDatabaseDataSource μέθοδος. Μέθοδος για ανάγνωση γεωχωρικών δεδομένων"
type: docs
weight: 10
url: /el/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Μέθοδος για ανάγνωση γεωχωρικών δεδομένων.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σύνδεση | DbConnection | Αντικείμενο Connection. |
| sqlParametrs | IDictionary`2 | Σύνολο παραμέτρων SQL |

### Τιμή επιστροφής

Επιστρέφει μια μοναδική παρουσία της InMemoryLayer τυλιγμένη σε ReadVectorWrapper για την εκτέλεση πρόσθετων μετασχηματισμών γεωμετρίας κατ' απαίτηση.

## Σχόλια

Η σύνδεση πρέπει να είναι διαμορφωμένη και σε ανοιχτή κατάσταση.

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

Μέθοδος για ανάγνωση γεωχωρικών δεδομένων εντός μιας συναλλαγής..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σύνδεση | DbConnection | Αντικείμενο Connection. |
| συναλλαγή | DbTransaction | Τρέχουσα συναλλαγή. |
| sqlParametrs | IDictionary`2 | Σύνολο παραμέτρων SQL |

### Τιμή επιστροφής

Επιστρέφει μια μοναδική παρουσία της InMemoryLayer τυλιγμένη σε ReadVectorWrapper για την εκτέλεση πρόσθετων μετασχηματισμών γεωμετρίας κατ' απαίτηση.

## Σχόλια

Η σύνδεση πρέπει να είναι διαμορφωμένη και σε ανοιχτή κατάσταση.

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


