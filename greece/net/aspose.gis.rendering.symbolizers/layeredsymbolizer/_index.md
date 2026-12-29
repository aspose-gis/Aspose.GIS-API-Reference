---
title: "Κλάση LayeredSymbolizer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer κλάση. Ένας συμβολιστής που αποδίδει πολλούς άλλους συμβολιστές"
type: docs
weight: 4280
url: /el/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

Ένας συμβολιστής που αποδίδει πολλούς άλλους συμβολιστές.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Δημιουργεί νέα παρουσία. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Δημιουργεί νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Λαμβάνει τον αριθμό των συμβολιστών. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Λαμβάνει τον συμβολιστή στο καθορισμένο δείκτη. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Καθορίζει τη σειρά απόδοσης. ByFeatures - αποδίδει όλους τους συμβολιστές για το χαρακτηριστικό, μετά προχωρά στο επόμενο χαρακτηριστικό. ByLayers - αποδίδει όλα τα χαρακτηριστικά με τον συμβολιστή, μετά προχωρά στον επόμενο συμβολιστή. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Προσθέτει τον καθορισμένο συμβολιστή. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Επιστρέφει έναν επαναλήπτη που διασχίζει τη συλλογή. |

### Δείτε επίσης

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


