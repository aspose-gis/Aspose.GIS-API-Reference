---
title: "GmlOptions.SchemaLocation"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Ιδιότητα GmlOptions. Λίστα ζευγών URI χωρισμένων με κενό. Το πρώτο URI σε κάθε ζεύγος είναι ένα URI του χώρου ονομάτων, το δεύτερο URI είναι μια Διαδρομή προς το σχήμα XML του χώρου ονομάτων. Εάν οριστεί σε null, το GmlDriver θα προσπαθήσει να διαβάσει το schemaLocation από το στοιχείο ρίζας του εγγράφου. Η προεπιλογή είναι null"
type: docs
weight: 50
url: /el/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

Λίστα ζευγών URI χωρισμένων με κενό. Το πρώτο URI σε κάθε ζεύγος είναι ένα URI του χώρου ονομάτων, το δεύτερο URI είναι μια Διαδρομή προς το σχήμα XML του χώρου ονομάτων. Εάν οριστεί σε `null`, το [`GmlDriver`](../../gmldriver/) θα προσπαθήσει να διαβάσει το schemaLocation από το στοιχείο ρίζας του εγγράφου. Η προεπιλογή είναι `null`.

```csharp
public string SchemaLocation { get; set; }
```

## Σχόλια

Το Aspose.GIS χρησιμοποιεί το σχήμα XML του αρχείου GML για να δημιουργήσει το [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). Από προεπιλογή, η θέση του σχήματος εξάγεται από το χαρακτηριστικό schemaLocation. Εάν δεν υπάρχει τέτοιο χαρακτηριστικό ή δείχνει σε μη έγκυρη θέση, το Aspose.GIS θα αποτύχει να διαβάσει το αρχείο GML. Σε αυτήν την περίπτωση - ορίστε αυτήν την επιλογή, ώστε το Aspose.GIS να μπορεί να φορτώσει το σχήμα.

## Παραδείγματα

"http://site.com/namespace http://site.com/schema.xsd"

### Δείτε επίσης

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


