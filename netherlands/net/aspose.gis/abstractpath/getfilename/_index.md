---
title: "AbstractPath.GetFileName"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "AbstractPath‑methode. Retourneert de bestandsnaam en extensie van deze AbstractPath"
type: docs
weight: 80
url: /nl/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Retourneert de bestandsnaam en extensie van deze [`AbstractPath`](../).

```csharp
public string GetFileName()
```

### Retourwaarde

De tekens na het laatste [`Separator`](../separator/)‑teken in de [`Location`](../location/). Als het laatste teken het [`Separator`](../separator/)‑teken is, wordt een lege tekenreeks geretourneerd. Als er geen [`Separator`](../separator/)‑tekens in de [`Location`](../location/) aanwezig zijn, wordt de [`Location`](../location/) zelf geretourneerd.

## Voorbeelden

Voor een `AbstractPath` met [`Location`](../location/) gelijk aan `"/directory/file.txt"` en [`Separator`](../separator/) gelijk aan `'/'`, retourneert deze methode `"file.txt"`.

### Zie ook

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


