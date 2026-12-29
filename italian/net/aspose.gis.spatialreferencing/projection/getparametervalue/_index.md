---
title: "Projection.GetParameterValue"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Projection. Ottiene il parametro con il nome specificato di questa proiezione"
type: docs
weight: 40
url: /it/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

Ottiene il parametro con il nome specificato di questa proiezione.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome del parametro. |
| type | ParameterType | Tipo di parametro. Definisce il fattore di unità che sarà deapplicato: se il tipo è Linear allora [`LinearParametersUnit`](../linearparametersunit/) sarà deapplicato e il risultato sarà in metri. se il tipo è Angular allora [`AngularParametersUnit`](../angularparametersunit/) sarà deapplicato e il risultato sarà in radianti. se il tipo è Other il valore del parametro sarà restituito 'as is'. |

### Valore di ritorno

Parametro con nome specificato.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è nullo. |
| InvalidOperationException | Non esiste alcun parametro con questo nome. |

### Vedi anche

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


