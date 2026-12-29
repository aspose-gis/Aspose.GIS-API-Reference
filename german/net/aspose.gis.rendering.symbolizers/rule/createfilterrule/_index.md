---
title: "Rule.CreateFilterRule"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Rule-Methode. Erstellt eine neue Regel, die einen Symbolizer auf das Feature anwendet, wann immer es den Filter besteht."
type: docs
weight: 20
url: /de/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Erstellt eine neue Regel, die einen Symbolizer auf das Feature anwendet, wann immer es den Filter besteht.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Filter | Func`2 | Bestimmt, wann Symbolizer verwendet werden soll. |
| symbolizer | VectorSymbolizer | Symbolizer, der anzuwenden ist. |

### Rückgabewert

Das neue Rule-Objekt.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Filter ist `null`. |

### Siehe auch

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


