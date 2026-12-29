---
title: "AbstractPath.Open"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "AbstractPath-Methode. Öffnet dieses AbstractPath als Datei."
type: docs
weight: 120
url: /de/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Öffnet dieses `AbstractPath` als Datei.

```csharp
public abstract Stream Open(FileAccess access)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Zugriff | FileAccess | Gibt eine Teilmenge von Operationen an, die an einem Stream durchgeführt werden können. |

### Rückgabewert

Ein Stream, der mit dem angegebenen FileAccess geöffnet wurde.

## Bemerkungen

Wenn *access* das Flag Write gesetzt hat und die Datei nicht existiert, muss ein Erben sie erstellen. Ein `AbstractPath` kann von `Aspose.GIS` mehrfach geöffnet werden. Dies ist erforderlich, um eine Datei unabhängig mit mehreren Streams zu lesen. Sie sollten das Ergebnis nicht zwischenspeichern, sondern jedes Mal, wenn diese Methode aufgerufen wird, einen neuen Stream zurückgeben.

### Siehe auch

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


