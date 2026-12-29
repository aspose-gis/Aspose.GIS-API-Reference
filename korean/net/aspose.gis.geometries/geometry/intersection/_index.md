---
title: "Geometry.Intersection"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 기하 객체와 지정된 기하 객체 사이의 교차를 생성합니다"
type: docs
weight: 270
url: /ko/net/aspose.gis.geometries/geometry/intersection/
---
## Geometry.Intersection method

이 기하와 지정된 기하 사이의 교차점을 생성합니다.

```csharp
public IGeometry Intersection(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 교차를 계산하기 위한 기하학. |

### 반환 값

이 기하학과 인수를 교차한 결과를 나타내는 기하학입니다. 결과 기하학은 이 기하학과 인수 모두에 존재하는 점 집합을 포함합니다.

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


