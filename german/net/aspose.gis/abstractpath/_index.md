---
title: "Klasse AbstractPath"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.AbstractPath Klasse. Ein AbstractPath ist eine Basisklasse für Klassen, die einen eindeutigen Ort in einer Umgebung ähnlich einem Dateisystem angeben, wie ein lokales Dateisystem, ein Remote-Dateispeicher oder ein ZIP-Archiv, unter anderem."
type: docs
weight: 10
url: /de/net/aspose.gis/abstractpath/
---
## AbstractPath class

Ein `AbstractPath` ist eine Basisklasse für Klassen, die einen eindeutigen Ort in einer Umgebung ähnlich einem Dateisystem angeben, wie ein lokales Dateisystem, ein Remote‑Dateispeicher oder ein ZIP‑Archiv, unter anderem.

```csharp
public abstract class AbstractPath
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Liest eine Zeichenkettenrepräsentation des Speicherorts dieses `AbstractPath`. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | Liest das Trennzeichen, das verwendet wird, um Verzeichnisebenen der Zeichenkette [`Location`](./location/) zu trennen. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Erstellt ein `AbstractPath`, das einen Ort im lokalen Dateisystem darstellt. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Erstellt ein `AbstractPath` aus einem Stream. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Kombiniert dieses `AbstractPath` mit angegebenen Pfadkomponenten. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Löscht eine Datei, auf die dieser Pfad zeigt. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Gibt die Erweiterung dieses `AbstractPath` zurück. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Gibt den Dateinamen und die Erweiterung dieses `AbstractPath` zurück. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Gibt den Dateinamen dieses `AbstractPath` ohne die Erweiterung zurück. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Ermittelt einen Wert, der angibt, ob dieser Pfad auf eine vorhandene Datei zeigt, die zum Lesen geöffnet werden kann. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Gibt Pfade zurück, die sich innerhalb dieses `AbstractPath` befinden, falls es ein Verzeichnis ist. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Öffnet dieses `AbstractPath` als Datei. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Gibt ein neues `AbstractPath` zurück, bei dem die Dateierweiterung auf den angegebenen Wert geändert wurde. |

## Bemerkungen

Ein `AbstractPath` kann einen Ort auf einem lokalen Dateisystem, einem Remote-Dateisystem oder einem externen Speicher wie dem Azure Blob Storage angeben und so weiter. Der Ort kann auf ein vorhandenes oder nicht vorhandenes dateiähnliches Objekt, verzeichnisähnliches Objekt zeigen oder eine andere für die jeweilige Umgebung sinnvolle Bedeutung haben. Zum Beispiel kann ein `AbstractPath`‑Erben, das einen Ort auf dem lokalen Dateisystem darstellt, auf eine vorhandene Datei, ein Verzeichnis oder auf einen noch nicht erstellten Ort im Dateisystem zeigen. Um einen neuen dateisystemähnlichen Speicher für `Aspose.GIS` verfügbar zu machen, sollte man diese Klasse erben und ihre abstrakten Methoden implementieren.

### Siehe auch

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


