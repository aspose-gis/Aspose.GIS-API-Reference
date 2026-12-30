---
title: "Arayüz ICircularString"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Geometries.ICircularString arayüzü. Noktalar arasında dairesel ara değerleme ile çoklu köşe eğrisi."
type: docs
weight: 2740
url: /tr/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

Noktalar arasında dairesel ara değerleme (interpolasyon) içeren çoklu köşeli bir eğri.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Bu geometrinin düzenlenebilir bir kopyasını alır. |

## Açıklamalar

`CircularString`, uç uca bağlanan bir veya daha fazla dairesel yay segmentinden oluşur. İlk üç nokta ilk segmenti tanımlar. İlk nokta yayının başlangıç noktasıdır. İkinci nokta, başlangıç ya da bitiş noktası olmayan yay üzerindeki herhangi bir ara noktadır. Üçüncü nokta yayının bitiş noktasıdır. Sonraki yaylar yalnızca ara ve bitiş noktalarıyla tanımlanır, çünkü başlangıç noktası önceki segmentin bitiş noktası olarak örtük şekilde tanımlanır.

### Ayrıca Bakınız

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


