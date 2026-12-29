---
title: "AbstractPath.Combine"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo AbstractPath. Combina questo AbstractPath con i componenti di percorso specificati"
type: docs
weight: 50
url: /it/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Combina questo [`AbstractPath`](../) con i componenti di percorso specificati.

```csharp
public virtual AbstractPath Combine(string location)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| location | String | Un componente di percorso da aggiungere a questo [`AbstractPath`](../). |

### Valore di ritorno

Un nuovo [`AbstractPath`](../) che punta a una [`Location`](../location/) risultante dalla combinazione delle location di questo [`AbstractPath`](../) e dell'argomento.

## Osservazioni

Di solito questo metodo non dovrebbe essere sovrascritto da un erede. L'implementazione predefinita concatena questa [`Location`](../location/) con l'argomento e chiama il metodo [`WithLocation`](../withlocation/) passando la stringa concatenata come argomento. Il risultato della combinazione è definito nel modo seguente: Se l'argomento inizia con il [`Separator`](../separator/), il risultato della combinazione è uguale all'argomento; Altrimenti, se la [`Location`](../location/) termina con il [`Separator`](../separator/), il risultato della combinazione è uguale a ` + `; Altrimenti, il risultato è uguale a ` + + `

### Vedi anche

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


