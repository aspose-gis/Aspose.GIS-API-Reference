---
title: "Projection.TryGetParameterValue"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Projection. Ottiene il parametro con il nome specificato di questa proiezione. Se non esiste tale parametro restituisce null"
type: docs
weight: 60
url: /it/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Ottiene il parametro con il nome specificato di questa proiezione. Se non esiste tale parametro - restituisce `null`.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome del parametro. |
| type | ParameterType | Tipo di parametro. Definisce il fattore di unità che sarà deapplicato: se il tipo è Linear allora [`LinearParametersUnit`](../linearparametersunit/) sarà deapplicato e il risultato sarà in metri. se il tipo è Angular allora [`AngularParametersUnit`](../angularparametersunit/) sarà deapplicato e il risultato sarà in radianti. se il tipo è Other il valore del parametro sarà restituito 'as is'. |

### Valore di ritorno

Parametro con nome specificato o `null` se non è presente.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è nullo. |

### Vedi anche

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


