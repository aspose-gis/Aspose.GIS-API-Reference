---
title: "RasterLayer.GetStatistics"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "RasterLayer 메서드. count, sum, mean, min, max 로 구성된 요약 통계를 계산합니다"
type: docs
weight: 160
url: /ko/net/aspose.gis.raster/rasterlayer/getstatistics/
---
## RasterLayer.GetStatistics method

카운트, 합계, 평균, 최소값, 최대값으로 구성된 요약 통계를 계산합니다.

```csharp
public RasterStatistics GetStatistics(int bandIndex = 0, bool excludeNodataValue = true)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| bandIndex | Int32 | 밴드의 인덱스입니다. 번호는 0부터 시작합니다. |
| excludeNodataValue | Boolean | 'nodata' 값을 제외하도록 허용합니다. 'excludeNodataValue'가 false로 설정되면 모든 픽셀이 고려됩니다. |

### 반환 값

요약 통계입니다.

### 또 보기

* class [RasterStatistics](../../rasterstatistics/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


