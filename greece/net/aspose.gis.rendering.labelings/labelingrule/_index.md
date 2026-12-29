---
title: "Κλάση LabelingRule"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.Rendering.Labelings.LabelingRule. Ένας κανόνας που ορίζεται από τον χρήστη για το RuleBasedLabeling"
type: docs
weight: 4080
url: /el/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

Ένας κανόνας που ορίζεται από τον χρήστη για [`RuleBasedLabeling`](../rulebasedlabeling/).

```csharp
public class LabelingRule
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Καθορίζει εάν το "filter-rule" πρέπει να εφαρμόσει ετικετοποίηση στο χαρακτηριστικό. Εάν επιστρέψει `true`, η ετικετοποίηση χρησιμοποιείται· διαφορετικά, το χαρακτηριστικό παραλείπεται. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτός ο κανόνας είναι "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτός ο κανόνας είναι "filter-rule". |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Ετικετοποίηση που θα εφαρμοστεί στο χαρακτηριστικό. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Δημιουργεί νέο κανόνα που εφαρμόζει ετικετοποίηση στο χαρακτηριστικό όποτε δεν ταιριάζει με κανέναν κανόνα φίλτρου. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Δημιουργεί νέο κανόνα που εφαρμόζει ετικετοποίηση στο χαρακτηριστικό όποτε περνά το φίλτρο. |

### Δείτε επίσης

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


