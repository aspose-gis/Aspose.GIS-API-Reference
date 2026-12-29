---
title: "Geometry.Crosses"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리와 지정된 지오메트리가 교차하는지 판단합니다."
type: docs
weight: 170
url: /ko/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

이 지오메트리와 지정된 지오메트리가 교차하는지 여부를 판단합니다.

```csharp
public bool Crosses(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |

### 반환 값

`true` 이 지오메트리가 다른 지오메트리를 "공간적으로 교차"하면; `false` 그렇지 않으면.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 DE-9IM 교차 행렬 관점에서 지오메트리가 교차하는지 테스트합니다. 두 지오메트리는 일부 내부 점은 공유하지만 모든 내부 점을 공유하지 않으며 교차 차원의 크기가 최소 하나의 지오메트리 차원보다 작을 때 서로 교차합니다. 즉, 두 [`LineString`](../../linestring/)가 'X' 모양을 이루면 교차하고, `LineString`이 폴리곤의 내부를 통과하면 `LineString`과 [`Polygon`](../../polygon/)이 교차합니다. DE-9IM 및 "공간적으로 교차" 관계에 대한 자세한 내용은 OpenGIS Simple Features Specification을 참조하십시오.

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


