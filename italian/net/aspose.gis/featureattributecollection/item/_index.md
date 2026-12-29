---
title: "FeatureAttributeCollection.Item"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà FeatureAttributeCollection. Ottiene o imposta il FeatureAttribute all'indice specificato"
type: docs
weight: 30
url: /it/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

Ottiene o imposta il [`FeatureAttribute`](../../featureattribute/) all'indice specificato.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| Parametro | Descrizione |
| --- | --- |
| indice | L'indice basato su zero dell'attributo da ottenere o impostare. |

### Valore di ritorno

L'attributo all'indice specificato.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | L'indice è fuori dall'intervallo. |
| InvalidOperationException | Tentativo di modificare una collezione bloccata. |

### Vedi anche

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

Ottiene o imposta il [`FeatureAttribute`](../../featureattribute/) con un nome specificato.

```csharp
public FeatureAttribute this[string name] { get; }
```

| Parametro | Descrizione |
| --- | --- |
| nome | Nome degli attributi. |

### Valore di ritorno

L'attributo con il nome specificato, o `null` se non viene trovato.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il nome dell'attributo è `null`. |

### Vedi anche

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


