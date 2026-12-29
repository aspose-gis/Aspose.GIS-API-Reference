---
title: "Κλάση Rule"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.Rendering.Symbolizers.Rule. Κανόνας που ορίζεται από τον χρήστη για το RuleBasedSymbolizer."
type: docs
weight: 4370
url: /el/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

Κανόνας που ορίζεται από τον χρήστη για το [`RuleBasedSymbolizer`](../rulebasedsymbolizer/).

```csharp
public class Rule
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Καθορίζει αν το "filter-rule" πρέπει να εφαρμόσει τον συμβολιστή στο χαρακτηριστικό. Εάν επιστρέφει `true`, ο συμβολιστής χρησιμοποιείται· διαφορετικά, το χαρακτηριστικό παραλείπεται. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτός ο κανόνας είναι "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτός ο κανόνας είναι "filter-rule". |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Συμβολιστής που θα εφαρμοστεί στο χαρακτηριστικό. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Δημιουργεί νέο κανόνα που εφαρμόζει έναν συμβολιστή στο χαρακτηριστικό όποτε δεν ταιριάζει με κανέναν κανόνα φίλτρου. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Δημιουργεί νέο κανόνα που εφαρμόζει έναν συμβολιστή στο χαρακτηριστικό όποτε περνά το φίλτρο. |

### Δείτε επίσης

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


