---
title: "AbstractPath.GetFileName"
second_title: "Aspose.GIS för .NET API-referens"
description: "AbstractPath-metod. Returnerar filnamnet och filändelsen för detta AbstractPath"
type: docs
weight: 80
url: /sv/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Returnerar filnamnet och filändelsen för detta [`AbstractPath`](../).

```csharp
public string GetFileName()
```

### Returvärde

Tecknen efter det sista [`Separator`](../separator/)‑tecknet i [`Location`](../location/). Om det sista tecknet är [`Separator`](../separator/)‑tecknet returneras en tom sträng. Om det inte finns några [`Separator`](../separator/)‑tecken i [`Location`](../location/), returneras själva [`Location`](../location/).

## Exempel

För ett `AbstractPath` med [`Location`](../location/) lika med `"/directory/file.txt"` och [`Separator`](../separator/) lika med `'/'`, returnerar denna metod `"file.txt"`.

### Se även

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


