---
title: "Klass MultiStreamPath"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.MultiStreamPath-klass. Denna klass arbetar med format som innehåller flera filer."
type: docs
weight: 3430
url: /sv/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Denna klass arbetar med format som innehåller flera filer.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | Skapa en instans av `MultiStreamPath`. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Hämtar en strängrepresentation av platsen för detta `AbstractPath`. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | Hämtar ett avgränsartecken som används för att separera katalognivåer i [`Location`](./location/)-strängen. |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | En uppsättning faktiska strömmar som är mappade till filnamn. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Kombinerar detta [`AbstractPath`](../abstractpath/) med angivna sökvägskomponenter. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Tar bort en fil som pekas på av denna sökväg. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Förstör objektet och dess innehåll. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Returnerar filändelsen för detta [`AbstractPath`](../abstractpath/). |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Returnerar filnamnet och filändelsen för detta [`AbstractPath`](../abstractpath/). |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Returnerar filnamnet för detta [`AbstractPath`](../abstractpath/) utan filändelsen. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Hämtar ett värde som indikerar om den här sökvägen pekar på en befintlig fil som kan öppnas för läsning. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Returnerar sökvägar som finns inuti detta `AbstractPath`, om det är en katalog. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Abstraherar en uppsättning öppna strömmande multi‑filformat för en sökväg för åtkomst till data. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Returnerar en ny [`AbstractPath`](../abstractpath/) med filändelsen ändrad till det angivna värdet. |

### Se även

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


