---
title: "Klass AbstractPath"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.AbstractPath-klass. En AbstractPath är en basklass för klasser som specificerar en unik plats i en miljö som liknar ett filsystem, såsom ett lokalt filsystem, en fjärrlagring eller ett ZIP‑arkiv, bland annat."
type: docs
weight: 10
url: /sv/net/aspose.gis/abstractpath/
---
## AbstractPath class

`AbstractPath` är en basklass för klasser som specificerar en unik plats i en miljö liknande ett filsystem, såsom ett lokalt filsystem, en fjärrlagring eller ett ZIP‑arkiv, bland annat.

```csharp
public abstract class AbstractPath
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Hämtar en strängrepresentation av platsen för detta `AbstractPath`. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | Hämtar ett avgränsartecken som används för att separera katalognivåer i [`Location`](./location/)-strängen. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Skapar en `AbstractPath` som representerar en plats på det lokala filsystemet. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Skapar en `AbstractPath` från en ström. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Kombinerar denna `AbstractPath` med angivna sökvägskomponenter. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Tar bort en fil som pekas på av denna sökväg. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Returnerar filändelsen för denna `AbstractPath`. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Returnerar filnamnet och filändelsen för denna `AbstractPath`. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Returnerar filnamnet för denna `AbstractPath` utan filändelsen. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Hämtar ett värde som indikerar om den här sökvägen pekar på en befintlig fil som kan öppnas för läsning. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Returnerar sökvägar som finns inuti detta `AbstractPath`, om det är en katalog. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Öppnar denna `AbstractPath` som en fil. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Returnerar en ny `AbstractPath` med filändelsen ändrad till det angivna värdet. |

## Anmärkningar

En `AbstractPath` kan specificera en plats på ett lokalt filsystem, en plats på ett fjärrfilssystem eller en extern lagring som Azure Blob Storage, och så vidare. Platsen kan peka på befintliga eller icke‑befintliga fil‑liknande objekt, katalog‑liknande objekt, eller ha någon annan betydelse som är rimlig för den miljö den tillhör. Till exempel kan en `AbstractPath`‑ärvare som representerar en plats på det lokala filsystemet peka på en befintlig fil, katalog eller på en plats i filsystemet som ännu inte har skapats. För att göra en ny filsystem‑liknande lagring tillgänglig för `Aspose.GIS` bör man ärva denna klass och implementera dess abstrakta metoder.

### Se även

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


