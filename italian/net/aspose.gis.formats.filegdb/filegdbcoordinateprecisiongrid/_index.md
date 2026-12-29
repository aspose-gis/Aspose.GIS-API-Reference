---
title: "Classe FileGdbCoordinatePrecisionGrid"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid classe. Una griglia di precisione delle coordinate all'interno di un layer FileGDB"
type: docs
weight: 1840
url: /it/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Una griglia di precisione delle coordinate all'interno di un layer FileGDB.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | Il costruttore predefinito. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | Ottiene o imposta l'origine della coordinata M. Se impostato a `null` viene usato il valore predefinito. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | Ottiene o imposta la scala della coordinata M. Se impostato a `null` viene usato il valore predefinito. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | Ottiene o imposta l'origine della coordinata X. Se impostato a `null` viene utilizzato il valore predefinito. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | Ottiene o imposta la scala delle coordinate X e Y. Se impostato a `null` viene utilizzato il valore predefinito. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Ottiene o imposta l'origine della coordinata Y. Se impostato a `null` viene utilizzato il valore predefinito. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Ottiene o imposta l'origine della coordinata Z. Se impostato a `null` viene utilizzato il valore predefinito. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Ottiene o imposta la scala della coordinata Z. Se impostato a `null` viene utilizzato il valore predefinito. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | Crea un nuovo `FileGdbCoordinatePrecisionGrid` in modo che tutti i valori all'interno di un rettangolo siano rappresentabili. |

## Osservazioni

La griglia di precisione delle coordinate definisce il dominio valido e la risoluzione delle coordinate nel layer FileGDB. L'origine definisce il percorso della griglia di precisione delle coordinate nello spazio. La scala definisce la risoluzione (più grande è la scala, più precisi sono i valori scritti). La griglia di precisione specifica l'intervallo valido dei valori per le coordinate:

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

Ogni coordinata nel [`VectorLayer`](../../aspose.gis/vectorlayer/) deve rientrare in questo intervallo. Le coordinate che sono al di fuori dell'intervallo possono causare errori di lettura in seguito e saranno elaborate in modo errato da ArcGIS. Se non specifichi alcuna proprietà (lasciandole `null`) verranno utilizzati i valori predefiniti. I valori predefiniti dipendono dal [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) del [`VectorLayer`](../../aspose.gis/vectorlayer/). Per i [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) geografici i valori predefiniti sono:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

Per i [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) proiettati i valori predefiniti sono:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

dove `XYTolerance`, `ZTolerance` e `MTolerance` sono valori provenienti da [`FileGdbOptions`](../filegdboptions/).

### Vedi anche

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


