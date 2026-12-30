---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileGdbCoordinatePrecisionGrid özelliği. X ve Y koordinatlarının ölçeğini alır veya ayarlar. Null olarak ayarlanırsa varsayılan kullanılır."
type: docs
weight: 60
url: /tr/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

X ve Y koordinatlarının ölçeğini alır veya ayarlar. `null` olarak ayarlanırsa varsayılan değer kullanılır.

```csharp
public double? XYScale { get; set; }
```

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Argüman pozitif değil. |

## Açıklamalar

Varsayılan değer `1e9` [`VectorLayer`](../../../aspose.gis/vectorlayer/) için coğrafi [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) ile ve `XYScale = 1 / XYTolerance * 10` [`VectorLayer`](../../../aspose.gis/vectorlayer/) için projeksiyonlu [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/).

### Ayrıca Bakınız

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


