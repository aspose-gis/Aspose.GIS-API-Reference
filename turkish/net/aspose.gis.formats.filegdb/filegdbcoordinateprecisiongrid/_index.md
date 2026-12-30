---
title: "Sınıf FileGdbCoordinatePrecisionGrid"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid sınıfı. Bir FileGDB katmanı içindeki koordinat hassasiyet ızgarası"
type: docs
weight: 1840
url: /tr/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Bir FileGDB katmanı içinde koordinat hassasiyet ızgarası.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | Varsayılan yapıcı. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | M koordinatının başlangıç noktasını alır veya ayarlar. `null` olarak ayarlanırsa varsayılan kullanılır. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | M koordinatının ölçeğini alır veya ayarlar. `null` olarak ayarlanırsa varsayılan kullanılır. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | X koordinatının başlangıç noktasını alır veya ayarlar. `null` olarak ayarlanırsa varsayılan değer kullanılır. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | X ve Y koordinatlarının ölçeğini alır veya ayarlar. `null` olarak ayarlanırsa varsayılan değer kullanılır. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Y koordinatının başlangıç noktasını alır veya ayarlar. `null` olarak ayarlanırsa varsayılan değer kullanılır. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Z koordinatının başlangıç noktasını alır veya ayarlar. `null` olarak ayarlanırsa varsayılan değer kullanılır. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Z koordinatının ölçeğini alır veya ayarlar. `null` olarak ayarlanırsa varsayılan değer kullanılır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | `FileGdbCoordinatePrecisionGrid` oluşturur, böylece bir dikdörtgen içindeki tüm değerler temsil edilebilir. |

## Açıklamalar

Koordinat hassasiyet ızgarası, FileGDB katmanındaki koordinatların geçerli alanını ve çözünürlüğünü tanımlar. Başlangıç, uzaydaki koordinat hassasiyet ızgarasının yolunu tanımlar. Ölçek, çözünürlüğü tanımlar (ölçek ne kadar büyükse, değerler o kadar hassas yazılır). Hassasiyet ızgarası, koordinatlar için geçerli değer aralığını belirtir:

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

`[`VectorLayer`](../../aspose.gis/vectorlayer/)` içindeki her koordinat bu aralıkta olmalıdır. Aralığın dışındaki koordinatlar daha sonra okuma hatalarına neden olabilir ve ArcGIS tarafından yanlış işlenir. Herhangi bir özellik belirtmezseniz (`null` tutarsanız) varsayılan değerler kullanılacaktır. Varsayılan değerler, [`VectorLayer`](../../aspose.gis/vectorlayer/)`in [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)`ine bağlıdır. Coğrafi [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) için varsayılanlar:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

Projeksiyonlu [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) için varsayılanlar:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

`XYTolerance`, `ZTolerance` ve `MTolerance` değerleri [`FileGdbOptions`](../filegdboptions/)`dan alınan değerlerdir.

### Ayrıca Bakınız

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


