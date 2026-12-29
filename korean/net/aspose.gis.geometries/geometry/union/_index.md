---
title: "Geometry.Union"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 기하학과 지정된 기하학을 결합합니다"
type: docs
weight: 440
url: /ko/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

이 기하와 지정된 기하를 합칩니다.

```csharp
public IGeometry Union(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 결합할 기하학. |

### 반환 값

이 기하학과 인수의 합집합을 나타내는 기하학. 결과 기하학은 이 기하학이나 인수에 존재하는 점 집합을 포함합니다.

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


