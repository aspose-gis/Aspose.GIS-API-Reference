---
title: "RasterLayer.GetSpatialPoint"
second_title: "Aspose.GIS for .NET API Referansı"
description: "RasterLayer yöntemi. Belirtilen sütun ve satırı mekansal koordinata dönüştürür"
type: docs
weight: 150
url: /tr/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

Belirtilen sütun ve satırı uzamsal koordinata dönüştürür.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| cellX | Int32 | Sütun (x-koordinatı) için değer. Numaralandırma 0'dan başlar. |
| cellY | Int32 | Satır (y-koordinatı) için değer. Numaralandırma 0'dan başlar. |

### Dönüş Değeri

Bir sütun ve satır verildiğinde sol üst köşenin x-koordinatını döndürür.

## Açıklamalar

Eğer herhangi bir parametre rasterin ilgili boyutunun aralığının dışına verilirse, rasterin ızgarasının sınırların dışına da uygulanabilir olduğu varsayılarak rasterin dışındaki koordinatları döndürür.

### Ayrıca Bakınız

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


