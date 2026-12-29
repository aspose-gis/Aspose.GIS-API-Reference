---
title: "Klasse MultiStreamPath"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.MultiStreamPath Klasse. Diese Klasse arbeitet mit Formaten, die mehrere Dateien enthalten."
type: docs
weight: 3430
url: /de/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Diese Klasse arbeitet mit Formaten, die mehrere Dateien enthalten.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | Erstellen Sie eine Instanz von `MultiStreamPath`. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Liest eine Zeichenkettenrepräsentation des Speicherorts dieses `AbstractPath`. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | Liest das Trennzeichen, das verwendet wird, um Verzeichnisebenen der Zeichenkette [`Location`](./location/) zu trennen. |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | Eine Menge tatsächlicher Streams, die Dateinamen zugeordnet sind. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Kombiniert dieses [`AbstractPath`](../abstractpath/) mit angegebenen Pfadkomponenten. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Löscht eine Datei, auf die dieser Pfad zeigt. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Zerstört das Objekt und dessen Inhalt. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Gibt die Erweiterung dieses [`AbstractPath`](../abstractpath/) zurück. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Gibt den Dateinamen und die Erweiterung dieses [`AbstractPath`](../abstractpath/) zurück. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Gibt den Dateinamen dieses [`AbstractPath`](../abstractpath/) ohne die Erweiterung zurück. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Ermittelt einen Wert, der angibt, ob dieser Pfad auf eine vorhandene Datei zeigt, die zum Lesen geöffnet werden kann. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Gibt Pfade zurück, die sich innerhalb dieses `AbstractPath` befinden, falls es ein Verzeichnis ist. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Abstrahiert einen Satz von offenen Streaming‑Multi‑Datei‑Formaten als Pfad zum Zugriff auf Daten. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Gibt einen neuen [`AbstractPath`](../abstractpath/) zurück, bei dem die Dateierweiterung auf den angegebenen Wert geändert wurde. |

### Siehe auch

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


