---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος DatabaseQueryDataSourceBuilder. Διαμορφώνει το όνομα του πεδίου από το οποίο θα εξαχθεί η γεωμετρία"
type: docs
weight: 40
url: /el/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Διαμορφώνει το όνομα του πεδίου από το οποίο θα εξαχθεί η γεωμετρία.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα του πεδίου γεωμετρίας. |

### Τιμή επιστροφής

[`DatabaseQueryDataSourceBuilder`](../)

## Σχόλια

Προς το παρόν υποστηριζόμενη δυαδική μορφή, δηλαδή στην πλευρά της βάσης δεδομένων οι μέθοδοι είναι ST_AsBinary, ST_AsWKB, ST_AsEWKB. Και αν χρησιμοποιείτε μεθόδους εκτός του Extended WKB, που ήδη περιέχει το srs id (srid), θα πρέπει να χρησιμοποιήσετε ένα πρόσθετο πεδίο με πληροφορίες srid και να το διαμορφώσετε μέσω του [`SridField`](../sridfield/).

### Δείτε επίσης

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


