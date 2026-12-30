---
title: "FeaturesSequence.WhereSmaller"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FeaturesSequence. Selecciona entidades cuyo valor de atributo es menor que el valor proporcionado"
type: docs
weight: 160
url: /es/net/aspose.gis/featuressequence/wheresmaller/
---
## FeaturesSequence.WhereSmaller&lt;T&gt; method

Selecciona las características cuyo valor de atributo es menor que el valor proporcionado.

```csharp
public virtual FeaturesSequence WhereSmaller<T>(string attributeName, T value)
```

| Parámetro | Descripción |
| --- | --- |
| T | Tipo del valor contra el cual comparar. |
| attributeName | Atributo por el cual filtrar. |
| valor | Valor contra el cual comparar. |

### Valor devuelto

Entidades con valor de atributo menor que el valor proporcionado.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | No existe ningún atributo con ese nombre en esta secuencia de características. |

### Ver también

* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


