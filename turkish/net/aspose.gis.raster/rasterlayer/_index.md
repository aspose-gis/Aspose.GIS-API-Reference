---
title: "Sınıf RasterLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Raster.RasterLayer sınıfı. Bir raster katmanı temsil eder"
type: docs
weight: 3830
url: /tr/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

Bir raster katmanı temsil eder.

```csharp
public abstract class RasterLayer : IDisposable
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | Raster katmanındaki bant sayısını alır. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | Raster sınırlarını alır. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | Rasterin hücre veya piksel boyutunu alır. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | Bu katmanı oluşturan [`Driver`](./driver/) öğesini alır. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | Rasterin yüksekliğini piksel olarak alır. Ayrıca satır sayısı olarak bilinir. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | Rasterin arka planını veya 'veri yok' değerlerini temsil eden değerleri alır. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | Rasterin uzamsal referans sistemini alır. Bilinmiyorsa `null` olabilir. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | Rasterin sol üst köşesinin x koordinatını alır. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | Rasterin sol üst köşesinin y koordinatını alır. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | Rasterin genişliğini piksel olarak alır. Ayrıca sütun sayısı olarak bilinir. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | Raster katmanını bir bant maskesi kullanarak kırpar). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | Raster katmanını bir şekil formu (ve bant maskesi) kullanarak kırpar. |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | `RasterLayer` tarafından kullanılan kaynakları serbest bırakır. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | Belirtilen indeksle bir band alır. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | Bu katmanın uzamsal kapsamını hesaplar. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | Belirtilen sütun ve satırı uzamsal koordinata dönüştürür. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | Sayım, toplam, ortalama, minimum, maksimum içeren özet istatistikleri hesaplar. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | Belirtilen hücredeki değerleri okur. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | Belirtilen bloktaki değerleri 1 boyutlu dizi olarak okur. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | Bir ifadede bant değerlerini okur ve işler. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | Raster katmanını başka birine dönüştürür. |

### Ayrıca Bakınız

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


