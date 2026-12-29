---
title: "Geometry.Difference"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 지정된 지오메트리를 이 지오메트리에서 뺍니다."
type: docs
weight: 180
url: /ko/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

지정된 지오메트리를 이 지오메트리에서 빼냅니다.

```csharp
public IGeometry Difference(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 뺄 지오메트리. |

### 반환 값

이 지오메트리와 인수의 차이를 나타내는 지오메트리. 결과 지오메트리는 이 지오메트리에는 존재하지만 인수에는 존재하지 않는 점 집합을 포함합니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | *other* 은 `null` 입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


