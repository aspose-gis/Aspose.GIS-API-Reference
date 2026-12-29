---
title: "Geometry.GetDistanceTo"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리와 지정된 지오메트리 사이의 최소 거리를 계산합니다."
type: docs
weight: 240
url: /ko/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

이 지오메트리와 지정된 지오메트리 사이의 최소 거리를 계산합니다.

```csharp
public double GetDistanceTo(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 거리를 찾을 지오메트리. |

### 반환 값

두 지오메트리가 모두 [`IsEmpty`](../isempty/)가 아닌 경우 - 지오메트리들 사이 가장 가까운 점들 간의 거리입니다. 하나라도 비어 있는 경우 -1이 반환됩니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


