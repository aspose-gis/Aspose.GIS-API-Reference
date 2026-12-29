---
title: "Geometry.GetConvexHull"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리의 볼록 껍질을 계산합니다"
type: docs
weight: 230
url: /ko/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

이 지오메트리의 볼록 껍질을 계산합니다.

```csharp
public IGeometry GetConvexHull()
```

### 반환 값

이 지오메트리의 볼록 껍질을 나타내는 지오메트리입니다. 이 지오메트리에 점이 없으면 결과는 [`Null`](../null/)입니다. 점이 하나만 있으면 결과는 해당 점입니다. 점이 두 개만 있으면 결과는 해당 점들을 포함하는 [`ILineString`](../../ilinestring/)입니다. 점이 세 개 이상이면 결과는 모든 지오메트리 점을 둘러싼 볼록 껍질을 나타내는 [`ILinearRing`](../../ilinearring/)입니다.

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


