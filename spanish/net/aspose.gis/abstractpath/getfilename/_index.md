---
title: "AbstractPath.GetFileName"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método AbstractPath. Devuelve el nombre de archivo y la extensión de este AbstractPath"
type: docs
weight: 80
url: /es/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Devuelve el nombre de archivo y la extensión de este [`AbstractPath`](../).

```csharp
public string GetFileName()
```

### Valor devuelto

Los caracteres después del último carácter [`Separator`](../separator/) en la [`Location`](../location/). Si el último carácter es el carácter [`Separator`](../separator/), se devuelve una cadena vacía. Si no hay caracteres [`Separator`](../separator/) en la [`Location`](../location/), se devuelve la propia [`Location`](../location/).

## Ejemplos

Para un `AbstractPath` con [`Location`](../location/) igual a \"/directory/file.txt\" y [`Separator`](../separator/) igual a '/', este método devuelve \"file.txt\".

### Ver también

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


