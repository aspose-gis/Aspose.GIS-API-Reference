---
title: "FeatureAttributeCollection.Item"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "FeatureAttributeCollection ιδιότητα. Επιστρέφει ή ορίζει το FeatureAttribute στο καθορισμένο δείκτη"
type: docs
weight: 30
url: /el/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

Αποκτά ή ορίζει το [`FeatureAttribute`](../../featureattribute/) στο καθορισμένο δείκτη.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| δείκτης | Ο δείκτης μηδενικής βάσης του χαρακτηριστικού για λήψη ή ορισμό. |

### Τιμή επιστροφής

Το χαρακτηριστικό στο καθορισμένο δείκτη.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Ο δείκτης είναι εκτός εύρους. |
| InvalidOperationException | Προσπάθεια τροποποίησης μιας κλειδωμένης συλλογής. |

### Δείτε επίσης

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

Αποκτά ή ορίζει το [`FeatureAttribute`](../../featureattribute/) με καθορισμένο όνομα.

```csharp
public FeatureAttribute this[string name] { get; }
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| όνομα | Όνομα των χαρακτηριστικών. |

### Τιμή επιστροφής

Το χαρακτηριστικό με το καθορισμένο όνομα, ή `null` αν δεν βρεθεί.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όνομα του χαρακτηριστικού είναι `null`. |

### Δείτε επίσης

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


