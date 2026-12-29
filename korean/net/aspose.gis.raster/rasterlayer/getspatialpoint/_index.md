---
title: "RasterLayer.GetSpatialPoint"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "RasterLayer 메서드. 지정된 열과 행을 공간 좌표로 변환합니다."
type: docs
weight: 150
url: /ko/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

지정된 열과 행을 공간 좌표로 변환합니다.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| cellX | Int32 | 열 (x-좌표)의 값입니다. 번호는 0부터 시작합니다. |
| cellY | Int32 | 행 (y-좌표)의 값입니다. 번호는 0부터 시작합니다. |

### 반환 값

열과 행을 기준으로 왼쪽 위 모서리의 x-좌표를 반환합니다.

## 비고

만약 매개변수 중 하나가 래스터의 해당 차원 범위를 벗어나면, 래스터의 그리드가 래스터 경계 밖에서도 적용된다고 가정하여 래스터 외부의 좌표를 반환합니다.

### 또 보기

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


