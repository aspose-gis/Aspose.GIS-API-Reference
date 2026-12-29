---
title: "VectorLayer.FindIndex"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος VectorLayer. Αναζήτηση δείκτη Χαρακτηριστικού σύμφωνα με την προϋπόθεση"
type: docs
weight: 140
url: /el/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Αναζήτηση δείκτη ενός [`Feature`](../../feature/) σύμφωνα με την προϋπόθεση.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| αντιστοίχιση | Func`2 | Καθοριστικό για αναζήτηση. |

### Τιμή επιστροφής

Ο δείκτης μηδενικής βάσης της πρώτης εμφάνισης ενός [`Feature`](../../feature/) που ταιριάζει με τις συνθήκες που ορίζονται από *match*, εάν βρεθεί· διαφορετικά, -1.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Εάν το καθοριστικό είναι null. |

### Δείτε επίσης

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


