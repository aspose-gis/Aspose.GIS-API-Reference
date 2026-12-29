---
title: "Map.Extent"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Map 속성. 렌더링할 지도의 경계를 지정합니다. null로 설정하면 렌더링 중에 모든 레이어의 모든 기하학을 포함하도록 범위가 계산됩니다"
type: docs
weight: 40
url: /ko/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

렌더링할 맵의 경계를 지정합니다. `null`로 설정하면, 모든 레이어의 모든 기하학을 포함하도록 렌더링 중에 범위가 계산됩니다.

```csharp
public Extent Extent { get; set; }
```

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/)는 `false`입니다. [`Width`](../../../aspose.gis/extent/width/)는 0 이하입니다. [`Height`](../../../aspose.gis/extent/height/)는 0 이하입니다. [`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/)는 `null`입니다. |

## 비고

범위의 공간 참조 시스템이 지도의 공간 참조 시스템과 다르면, 렌더링 중에 범위가 대상 공간 참조 시스템으로 변환됩니다.

### 또 보기

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


