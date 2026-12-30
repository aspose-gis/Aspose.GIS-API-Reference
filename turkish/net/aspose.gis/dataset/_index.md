---
title: "Sınıf Dataset"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Dataset sınıfı. Bir veri kümesi, VectorLayer örneklerinin koleksiyonudur"
type: docs
weight: 1430
url: /tr/net/aspose.gis/dataset/
---
## Dataset class

Bir veri kümesi, [`VectorLayer`](../vectorlayer/) örneklerinin koleksiyonudur.

```csharp
public abstract class Dataset : IDisposable
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Bu veri kümesinin vektör katmanları oluşturup oluşturamayacağını gösteren bir değer alır. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Bu veri kümesinin vektör katmanlarını kaldırıp kaldıramayacağını gösteren bir değer alır. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Bu veri kümesini örnekleyen [`Driver`](./driver/) öğesini alır. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Bu veri kümesindeki katman sayısını alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Bir veri kümesi oluşturur. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Bir veri kümesi oluşturur. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Bir veri kümesi oluşturur. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Bir veri kümesi oluşturur. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Veri kümesini açar. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Veri kümesini açar. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Veri kümesini açar. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Veri kümesini açar. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Veri kümesini açar. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Yeni bir vektör katmanı oluşturur ve ekleme için açar. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Yeni bir vektör katmanı oluşturur ve ekleme için açar. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Yeni bir vektör katmanı oluşturur ve ekleme için açar. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Belirtilen adla yeni bir vektör katmanı oluşturur ve ekleme için açar. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Belirtilen adla yeni bir vektör katmanı oluşturur ve ekleme için açar. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | `Dataset` tarafından kullanılan kaynakları serbest bırakır. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Belirtilen adla katmanı düzenleme için açar. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Belirtilen adla katmanı düzenleme için açar. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Belirtilen indeksteki katmanın adını alır. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Mevcut veri kümesinin belirli bir ada sahip bir katmanı olup olmadığını kontrol eder |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Belirtilen adla katmanı okuma için açar. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Belirtilen indeksteki katmanı okuma için açar. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Belirtilen adla vektör katmanını kaldırır. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Belirtilen indeksteki vektör katmanını kaldırır. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Veri kümesindeki katmanı yeniden adlandır |

### Ayrıca Bakınız

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


