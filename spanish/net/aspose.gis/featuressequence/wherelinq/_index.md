---
title: "FeaturesSequence.WhereLinq"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FeaturesSequence. Combina criterios de selección en una única consulta usando linq"
type: docs
weight: 110
url: /es/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Combina criterios de selección en una única consulta usando linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filteringPredicate | Func`2 | Función lambda para filtrar. |

### Valor devuelto

Características con valor de atributo que satisface las condiciones de selección.

### Excepciones

| excepción | condición |
| --- | --- |
| NullReferenceException | Si la secuencia base es null o el predicado es null. |

### Ver también

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


