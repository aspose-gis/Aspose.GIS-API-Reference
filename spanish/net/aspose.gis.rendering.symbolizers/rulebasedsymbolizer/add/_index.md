---
title: "RuleBasedSymbolizer.Add"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método RuleBasedSymbolizer. Añade una nueva Regla"
type: docs
weight: 40
url: /es/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Añade una nueva [`Rule`](../../rule/).

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filter | Func`2 | Determina cuándo se debe aplicar el simbolizador a una entidad. |
| symbolizer | VectorSymbolizer | Simbolizador a aplicar a una entidad cuando *filter* devuelve verdadero. |

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Agrega una regla.

```csharp
public void Add(Rule rule)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| regla | Rule | Regla a añadir. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |

### Ver también

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


