---
title: "RuleBasedLabeling.Add"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος RuleBasedLabeling. Προσθέτει νέο LabelingRule"
type: docs
weight: 40
url: /el/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Προσθέτει νέο [`LabelingRule`](../../labelingrule/).

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filter | Func`2 | Καθορίζει πότε πρέπει να εφαρμοστεί η ετικετοθέτηση σε ένα χαρακτηριστικό. |
| labeling | Labeling | Ετικετοθέτηση που θα εφαρμοστεί σε ένα χαρακτηριστικό όταν το *filter* επιστρέφει true. |

### Δείτε επίσης

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Προσθέτει έναν κανόνα.

```csharp
public void Add(LabelingRule rule)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| κανόνας | LabelingRule | Κανόνας για προσθήκη. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |

### Δείτε επίσης

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


