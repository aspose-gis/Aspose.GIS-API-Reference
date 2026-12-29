---
title: "Klasse RuleBasedSymbolizer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer class. Past een symbolizer toe op feature-geometrieën volgens door de gebruiker gedefinieerde regels"
type: docs
weight: 4380
url: /nl/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

Past een symbolizer toe op feature-geometrieën volgens door de gebruiker gedefinieerde regels.

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | De standaardconstructor. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | Haalt het aantal regels op. |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | Haalt de regel op op de opgegeven index. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | Voegt een regel toe. |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Voegt een nieuwe [`Rule`](../rule/) toe. |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | Voegt een symbolizer toe die wordt toegepast op features die niet overeenkomen met een filterregel. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | Retourneert een enumerator die door de regels iterereert. |

### Zie ook

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


