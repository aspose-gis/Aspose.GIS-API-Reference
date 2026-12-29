---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος DatabaseQueryDataSourceBuilder. Διαμορφώστε το παραγόμενο στρώμα ώστε να παρακολουθεί αλλαγές και δημιουργήστε μια πηγή δεδομένων για συγχρονισμό των αλλαγών που έγιναν"
type: docs
weight: 20
url: /el/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Διαμορφώστε το αποτέλεσμα στρώματος ώστε να παρακολουθεί τις αλλαγές και δημιουργήστε μια πηγή δεδομένων για συγχρονισμό των πραγματοποιημένων αλλαγών.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| tableName | String | Το όνομα του πίνακα όπου θα γίνουν οι αλλαγές. |
| identityAttribute | String | Ένα χαρακτηριστικό ενός στοιχείου που θα θεωρείται ως μοναδικό αναγνωριστικό του στοιχείου. |
| overwriteSameKey | Boolean | Εάν αυτή η σημαία οριστεί σε true, τότε τα νεοεισαχθέντα χαρακτηριστικά με μοναδικό αναγνωριστικό που είναι ήδη παρόν στο στρώμα, το τρέχον θα αντικατασταθεί, και τα δεδομένα θα διαβαστούν ως ενημερωμένα εάν εντοπιστούν διαφορές. |
| dbFunc | String | Συνάρτηση που θα παρασχεθεί στο ερώτημα SQL για να μετατρέψει τα δυαδικά δεδομένα σε γεωγραφική αναπαράσταση δεδομένων της τρέχουσας βάσης. |

### Τιμή επιστροφής

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### Δείτε επίσης

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


