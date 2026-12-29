---
title: "RasterLayer.Warp"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "RasterLayer 메서드. 래스터 레이어를 다른 레이어로 워프합니다"
type: docs
weight: 210
url: /ko/net/aspose.gis.raster/rasterlayer/warp/
---
## RasterLayer.Warp method

래스터 레이어를 다른 레이어로 워프합니다.

```csharp
public RasterLayer Warp(WarpOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 옵션 | WarpOptions | 재투영 절차에 대한 옵션입니다. |

### 반환 값

워프된 래스터 레이어입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 null일 수 없습니다. 매개변수 이름: options. |
| ArgumentException | 알 수 없는 원본 공간 참조 시스템입니다. |
| InvalidOperationException | 원본 레이어는 다른 WarpRasterLayer가 될 수 없습니다. |

### 또 보기

* class [WarpOptions](../../warpoptions/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


