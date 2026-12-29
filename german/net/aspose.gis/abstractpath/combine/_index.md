---
title: "AbstractPath.Combine"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "AbstractPath-Methode. Kombiniert dieses AbstractPath mit angegebenen Pfadkomponenten"
type: docs
weight: 50
url: /de/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Kombiniert dieses [`AbstractPath`](../) mit angegebenen Pfadkomponenten.

```csharp
public virtual AbstractPath Combine(string location)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| location | String | Eine Pfadkomponente, die an dieses [`AbstractPath`](../) angehängt wird. |

### Rückgabewert

Ein neues [`AbstractPath`](../), das auf eine [`Location`](../location/) zeigt, die eine Kombination der Orte dieses [`AbstractPath`](../) und des Arguments ist.

## Bemerkungen

Normalerweise sollte diese Methode von einem Erben nicht überschrieben werden. Die Standardimplementierung verkettet diese [`Location`](../location/) mit dem Argument und ruft die [`WithLocation`](../withlocation/)‑Methode mit dem verketteten String als Argument auf. Das Ergebnis der Kombination wird wie folgt definiert: Wenn das Argument mit dem [`Separator`](../separator/) beginnt, ist das Kombinationsergebnis das Argument; andernfalls, wenn [`Location`](../location/) mit dem [`Separator`](../separator/) endet, ist das Kombinationsergebnis ` + `; andernfalls ist das Ergebnis ` + + `.

### Siehe auch

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


