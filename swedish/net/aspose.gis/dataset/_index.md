---
title: "Klass Dataset"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Dataset-klass. En dataset är samlingen av VectorLayer‑instanser"
type: docs
weight: 1430
url: /sv/net/aspose.gis/dataset/
---
## Dataset class

En dataset är samlingen av [`VectorLayer`](../vectorlayer/)‑instanser.

```csharp
public abstract class Dataset : IDisposable
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Hämtar ett värde som indikerar om detta dataset kan skapa vektorlager. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Hämtar ett värde som indikerar om detta dataset kan ta bort vektorlager. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Hämtar [`Driver`](./driver/) som instansierade detta dataset. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Hämtar antalet lager i detta dataset. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Skapar ett dataset. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Skapar ett dataset. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Skapar ett dataset. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Skapar ett dataset. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Öppnar datasetet. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Öppnar datasetet. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Öppnar datasetet. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Öppnar datasetet. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Öppnar datasetet. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Skapar ett nytt vektorlager och öppnar det för tillägg. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Skapar ett nytt vektorlager och öppnar det för tillägg. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Skapar ett nytt vektorlager och öppnar det för tillägg. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Skapar ett nytt vektorlager med angivet namn och öppnar det för tillägg. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Skapar ett nytt vektorlager med angivet namn och öppnar det för tillägg. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | Frigör resurserna som används av `Dataset`. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Öppnar lagret med angivet namn för redigering. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Öppnar lagret med angivet namn för redigering. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Hämtar namnet på lagret på angivet index. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Kontrollera om det aktuella datasetet har ett lager med ett specifikt namn |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Öppnar lagret med angivet namn för läsning. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Öppnar lagret på angivet index för läsning. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Tar bort vektorlager med angivet namn. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Tar bort vektorlager på angivet index. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Byt namn på lager i dataset |

### Se även

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


