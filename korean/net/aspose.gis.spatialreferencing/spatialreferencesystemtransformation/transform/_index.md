---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystemTransformation 메서드. 소스 공간 참조 시스템에서 대상 공간 참조 시스템으로 기하학을 변환합니다"
type: docs
weight: 40
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

소스 공간 기준 시스템에서 대상 공간 기준 시스템으로 기하학을 변환합니다.

```csharp
public Geometry Transform(IGeometry geometry)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 지오메트리 | IGeometry | 변환할 기하학. |

### 반환 값

대상 공간 참조 시스템의 새로운 기하학.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 기하학이 `null`입니다. |
| ArgumentException | Geometries [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) 은 `null`이 아니며 [`Source`](../source/)와 동등하지 않습니다. |
| [TransformationException](../../transformationexception/) | 변환에 실패했습니다. |

### 또 보기

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


