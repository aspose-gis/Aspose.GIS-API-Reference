---
title: "VectorLayer.Item"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "VectorLayer ιδιότητα. Επιστρέφει το Feature στο καθορισμένο δείκτη."
type: docs
weight: 70
url: /el/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Επιστρέφει το [`Feature`](../../feature/) στο καθορισμένο δείκτη.

```csharp
public virtual Feature this[int index] { get; }
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| δείκτης | Ο δείκτης του χαρακτηριστικού. |

### Property Value

Το [`Feature`](../../feature/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Εκτοξεύεται εάν το στρώμα ανοίξει μόνο για εγγραφή. |
| ArgumentOutOfRangeException | Ο δείκτης είναι εκτός εύρους. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του χαρακτηριστικού από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


