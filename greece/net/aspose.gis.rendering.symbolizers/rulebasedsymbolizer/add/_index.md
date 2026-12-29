---
title: "RuleBasedSymbolizer.Add"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος RuleBasedSymbolizer. Προσθέτει νέο Rule"
type: docs
weight: 40
url: /el/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Προσθέτει νέο [`Rule`](../../rule/).

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filter | Func`2 | Καθορίζει πότε ο συμβολιστής πρέπει να εφαρμοστεί σε ένα χαρακτηριστικό. |
| symbolizer | VectorSymbolizer | Συμβολιστής που θα εφαρμοστεί σε ένα χαρακτηριστικό όταν το *filter* επιστρέφει true. |

### Δείτε επίσης

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Προσθέτει έναν κανόνα.

```csharp
public void Add(Rule rule)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| κανόνας | Rule | Κανόνας για προσθήκη. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |

### Δείτε επίσης

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


