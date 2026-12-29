---
title: "Geometry.Covers"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리가 지정된 지오메트리를 포함하는지 여부를 결정합니다"
type: docs
weight: 160
url: /ko/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

이 지오메트리가 지정된 지오메트리를 포함하는지 여부를 판단합니다.

```csharp
public bool Covers(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |

### 반환 값

`true` 이 지오메트리가 다른 지오메트리를 "공간적으로 포함"하면. `false` 그렇지 않으면.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 DE-9IM 교차 행렬 측면에서 한 지오메트리가 다른 지오메트리를 포함하는지를 테스트합니다. 한 지오메트리가 다른 지오메트리의 모든 점을 포함하면 해당 지오메트리는 다른 지오메트리를 포함합니다. 이 메서드는 [`SpatiallyContains`](../../igeometry/spatiallycontains/)와 유사하지만, 내부와 경계 점을 구분하지 않기 때문에 `true`를 더 자주 반환합니다. 따라서 지오메트리 A가 지오메트리 B의 경계에 위치하면, [`SpatiallyContains`](../../igeometry/spatiallycontains/)는 `false`를 반환하지만 이 메서드는 `true`를 반환합니다. 이 메서드는 다음과 동등합니다:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### 또 보기

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


