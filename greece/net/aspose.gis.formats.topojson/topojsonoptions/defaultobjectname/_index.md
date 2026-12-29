---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Ιδιότητα **TopoJsonOptions**. Όνομα του αντικειμένου όπου τα χαρακτηριστικά τοποθετούνται εξ ορισμού."
type: docs
weight: 20
url: /el/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Όνομα του αντικειμένου όπου τα χαρακτηριστικά τοποθετούνται εξ ορισμού.

```csharp
public string DefaultObjectName { get; set; }
```

## Σχόλια

Αυτή είναι επιλογή εγγραφής - δεν επηρεάζει την ανάγνωση. Το **TopoJSON** μπορεί να περιέχει οποιονδήποτε αριθμό ονομασμένων αντικειμένων. Κάθε τέτοιο αντικείμενο μπορεί να περιέχει πολλαπλά χαρακτηριστικά. Για να καθορίσετε σε ποιο αντικείμενο θα τοποθετήσετε το χαρακτηριστικό σας, χρησιμοποιήστε την ιδιότητα [`ObjectNameAttribute`](../objectnameattribute/). Εάν η ιδιότητα με όνομα [`ObjectNameAttribute`](../objectnameattribute/) είναι `null` ή δεν έχει οριστεί για κάποιο χαρακτηριστικό, αυτό το χαρακτηριστικό προστίθεται στο αντικείμενο με το όνομα `DefaultObjectName`. Εάν η ιδιότητα με όνομα [`ObjectNameAttribute`](../objectnameattribute/) δεν υπάρχει στη συλλογή [`Attributes`](../../../aspose.gis/vectorlayer/attributes/), όλα τα χαρακτηριστικά τοποθετούνται στο αντικείμενο με το όνομα [`ObjectNameAttribute`](../objectnameattribute/). Η προεπιλεγμένη τιμή είναι "unnamed".

### Δείτε επίσης

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


