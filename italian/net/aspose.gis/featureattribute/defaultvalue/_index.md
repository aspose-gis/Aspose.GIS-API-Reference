---
title: "FeatureAttribute.DefaultValue"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "FeatureAttribute proprietà. Ottiene o imposta un valore per l'attributo che indica dati mancanti"
type: docs
weight: 50
url: /it/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Ottiene o imposta un valore per l'attributo, che indica dati mancanti.

```csharp
public object DefaultValue { get; set; }
```

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | L'attributo è bloccato. |
| InvalidOperationException | L'attributo non consente valori `null`. |

## Osservazioni

Questo è il valore che rappresenta un'informazione mancante, quando un attributo non consente il valore `null`. Per gli attributi che consentono valori `null` ([`CanBeNull`](../canbenull/) == `true`), `DefaultValue` è `null` a meno che non sia modificato esplicitamente.

### Vedi anche

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


