---
title: "Klasse RuleBasedSymbolizer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer class. Wendet einen Symbolisierer auf Feature-Geometrien gemäß benutzerdefinierten Regeln an."
type: docs
weight: 4380
url: /de/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

Wendet einen Symbolizer auf Feature-Geometrien gemäß benutzerdefinierter Regeln an.

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | Der Standardkonstruktor. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | Gibt die Anzahl der Regeln zurück. |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | Gibt die Regel am angegebenen Index zurück. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | Fügt eine Regel hinzu. |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Fügt neue [`Rule`](../rule/) hinzu. |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | Fügt einen Symbolisierer hinzu, der auf Features angewendet wird, die keiner Filterregel entsprechen. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | Gibt einen Enumerator zurück, der durch die Regeln iteriert. |

### Siehe auch

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


