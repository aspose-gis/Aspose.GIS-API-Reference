---
title: "RuleBasedLabeling.Add"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método RuleBasedLabeling. Añade un nuevo LabelingRule"
type: docs
weight: 40
url: /es/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Añade un nuevo [`LabelingRule`](../../labelingrule/).

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filter | Func`2 | Determina cuándo se debe aplicar el etiquetado a una entidad. |
| labeling | Labeling | Etiquetado a aplicar a una entidad cuando *filter* devuelve true. |

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Agrega una regla.

```csharp
public void Add(LabelingRule rule)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| regla | LabelingRule | Regla a añadir. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |

### Ver también

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


