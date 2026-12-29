---
title: "GmlOptions.RestoreSchema"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Ιδιότητα GmlOptions. Καθορίζει εάν το Aspose.GIS επιτρέπεται να αναλύει τα χαρακτηριστικά σε ένα αρχείο Gml στο οποίο λείπει ή δεν μπορεί να φορτωθεί το σχήμα XML. Εάν οριστεί σε true, ο αναγνώστης Aspose.GIS δεν απαιτεί την παρουσία σχήματος XML. Η προεπιλογή είναι false"
type: docs
weight: 40
url: /el/net/aspose.gis.formats.gml/gmloptions/restoreschema/
---
## GmlOptions.RestoreSchema property

Καθορίζει αν το Aspose.GIS επιτρέπεται να αναλύει ιδιότητες σε αρχείο Gml όταν λείπει ή δεν μπορεί να φορτωθεί ένα σχήμα XML. Εάν οριστεί σε `true`, ο αναγνώστης Aspose.GIS δεν απαιτεί την παρουσία σχήματος XML. Η προεπιλογή είναι `false`.

```csharp
public bool RestoreSchema { get; set; }
```

## Σχόλια

Ο οδηγός προσπαθεί να αναλύσει αυτόματα τις κλάσεις χαρακτηριστικών και τις σχετικές ιδιότητές τους σαρώντας το αρχείο και αναζητώντας “γνωστά” αντικείμενα για να καθορίσει την οργάνωση. Παρόλο που αυτή η προσέγγιση είναι επιρρεπής σε σφάλματα, έχει το πλεονέκτημα ότι λειτουργεί για αρχεία GML ακόμη και αν το σχετικό σχήμα XML έχει χαθεί ή δεν μπορεί να φορτωθεί από το Διαδίκτυο.

### Δείτε επίσης

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


