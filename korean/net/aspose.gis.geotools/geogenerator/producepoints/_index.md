---
title: "GeoGenerator.ProducePoints"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GeoGenerator 메서드. 지정된 영역에 속하는 점 배열을 생성합니다"
type: docs
weight: 20
url: /ko/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

지정된 영역에 속하는 점 배열을 생성합니다.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| rect | Extent | 지정된 영역 (see [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | 점 생성 옵션 (see [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### 반환 값

점 배열 (see enumeration of [`IGeometry`](../../../aspose.gis.geometries/igeometry/)).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 점의 수는 1보다 커야 합니다. |
| NullReferenceException | Extent는 값이 있어야 합니다 (NULL가 아니어야 합니다). |

### 또 보기

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


