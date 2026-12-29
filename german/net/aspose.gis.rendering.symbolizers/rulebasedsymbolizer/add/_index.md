---
title: "RuleBasedSymbolizer.Add"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "RuleBasedSymbolizer-Methode. Fügt eine neue Regel hinzu."
type: docs
weight: 40
url: /de/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Fügt neue [`Rule`](../../rule/).

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Filter | Func`2 | Bestimmt, wann der Symbolizer auf ein Feature angewendet werden soll. |
| symbolizer | VectorSymbolizer | Symbolizer, der auf ein Feature angewendet wird, wenn *filter* true zurückgibt. |

### Siehe auch

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Fügt eine Regel hinzu.

```csharp
public void Add(Rule rule)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Regel | Regel | Regel zum Hinzufügen. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |

### Siehe auch

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


