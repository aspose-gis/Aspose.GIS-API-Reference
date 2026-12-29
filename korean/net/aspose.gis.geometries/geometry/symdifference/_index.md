---
title: "Geometry.SymDifference"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 기하학과 지정된 기하학 사이의 대칭 차이를 생성합니다"
type: docs
weight: 380
url: /ko/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

이 기하와 지정된 기하 사이의 대칭 차이를 생성합니다.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 대칭 차이를 계산할 기하학. |

### 반환 값

이 기하학과 인수의 대칭 차이를 나타내는 기하학. 결과 기하학은 두 기하학 중 하나에만 존재하고 두 기하학 모두에 존재하지 않는 점 집합을 포함합니다.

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


