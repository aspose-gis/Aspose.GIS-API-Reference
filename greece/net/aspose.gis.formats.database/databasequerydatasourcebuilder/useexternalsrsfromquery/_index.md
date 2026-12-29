---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος DatabaseQueryDataSourceBuilder. Σας επιτρέπει να διαμορφώσετε την πηγή δεδομένων ώστε να χρησιμοποιεί δεδομένα τρίτων συστημάτων αναφοράς χωρικών, παρακάμπτοντας τα προεγκατεστημένα δεδομένα στη βιβλιοθήκη Aspose.GIS"
type: docs
weight: 60
url: /el/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Σας επιτρέπει να διαμορφώσετε την πηγή δεδομένων ώστε να χρησιμοποιεί δεδομένα τρίτων για το σύστημα αναφοράς χώρου, παρακάμπτοντας τα προεγκατεστημένα δεδομένα στη βιβλιοθήκη Aspose.GIS.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| srsQuery | String | Ερώτημα για την ανάκτηση πληροφοριών σχετικά με πρόσθετα χωρικά συστήματα συντεταγμένων που χρησιμοποιούνται στο κύριο ερώτημα για την ανάκτηση στοιχείων. |

### Τιμή επιστροφής

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Σχόλια

Είναι σημαντικό να γνωρίζετε ότι σε περίπτωση έλλειψης στη λίστα των συστημάτων αναφοράς χωρικών που εξάγονται εκ των προτέρων από τη βάση δεδομένων αλλά χρησιμοποιούνται στο κύριο ερώτημα, η βιβλιοθήκη θα προσπαθήσει να χρησιμοποιήσει το ενσωματωμένο srs. Παράδειγμα ερωτήματος: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### Δείτε επίσης

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


