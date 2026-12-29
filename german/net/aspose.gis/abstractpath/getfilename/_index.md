---
title: "AbstractPath.GetFileName"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "AbstractPath-Methode. Gibt den Dateinamen und die Erweiterung dieses AbstractPath zurück."
type: docs
weight: 80
url: /de/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Gibt den Dateinamen und die Erweiterung dieses [`AbstractPath`](../) zurück.

```csharp
public string GetFileName()
```

### Rückgabewert

Die Zeichen nach dem letzten [`Separator`](../separator/)-Zeichen in der [`Location`](../location/). Ist das letzte Zeichen das [`Separator`](../separator/)-Zeichen, wird ein leerer String zurückgegeben. Gibt es kein [`Separator`](../separator/)-Zeichen in der [`Location`](../location/), wird die [`Location`](../location/) selbst zurückgegeben.

## Beispiele

Für einen `AbstractPath` mit [`Location`](../location/) gleich `"/directory/file.txt"` und [`Separator`](../separator/) gleich `'/'` gibt diese Methode `"file.txt"` zurück.

### Siehe auch

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


