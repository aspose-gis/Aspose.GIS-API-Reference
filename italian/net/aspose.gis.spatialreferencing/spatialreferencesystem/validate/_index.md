---
title: "SpatialReferenceSystem.Validate"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo SpatialReferenceSystem. Determina se questo SRS è valido"
type: docs
weight: 240
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

Determina se questo SRS è valido.

```csharp
public abstract bool Validate(out string errorMessage)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| errorMessage | String& | Se il metodo restituisce `false`, questa è la descrizione dell'invalidità. |

### Valore di ritorno

`true` se il SRS è valido, `false` altrimenti.

## Osservazioni

Un SRS valido deve avere un ellissoide valido. - Un SRS geografico deve avere esattamente un asse Est/Ovest, esattamente un asse Nord/Sud e un asse opzionale Su/Giù (l'asse opzionale è presente quando il SRS geografico è un composto di SRS geografico 2D e SRS verticale). - Un SRS proiettato deve avere esattamente un asse Est/Ovest, esattamente un asse Nord/Sud e un asse opzionale Su/Giù (l'asse opzionale è presente quando il SRS proiettato è un composto di SRS geografico 2D e SRS verticale). - Un SRS geocentrico deve avere esattamente un asse Est/Ovest, esattamente un asse Nord/Sud e esattamente un altro asse. - Un SRS verticale deve avere esattamente un asse Su/Giù. - Un SRS locale deve avere almeno un asse. Le direzioni degli assi non sono in metri. - Un SRS composto deve essere una combinazione di un SRS Geografico/Proiettato valido e un SRS verticale valido.

### Vedi anche

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


