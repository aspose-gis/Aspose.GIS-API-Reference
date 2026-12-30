---
title: "AbstractPath.Combine"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método AbstractPath. Combina este AbstractPath con los componentes de ruta especificados."
type: docs
weight: 50
url: /es/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Combina este [`AbstractPath`](../) con los componentes de ruta especificados.

```csharp
public virtual AbstractPath Combine(string location)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| location | String | Un componente de ruta para añadir a este [`AbstractPath`](../). |

### Valor devuelto

Un nuevo [`AbstractPath`](../) que apunta a una [`Location`](../location/) que es una combinación de las ubicaciones de este [`AbstractPath`](../) y del argumento.

## Observaciones

Normalmente este método no debe ser sobrescrito por un heredero. La implementación predeterminada concatena esta [`Location`](../location/) con el argumento y llama al método [`WithLocation`](../withlocation/) con la cadena concatenada como argumento. El resultado de la combinación se define de la siguiente manera: Si el argumento comienza con el [`Separator`](../separator/), el resultado de la combinación es igual al argumento; de lo contrario, si la [`Location`](../location/) termina con el [`Separator`](../separator/), el resultado de la combinación es igual a ` + `; de lo contrario, el resultado es igual a ` + + `

### Ver también

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


