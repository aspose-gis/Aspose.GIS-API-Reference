---
title: "GeoGenerator.ProduceStars"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GeoGenerator 메서드. 주어진 영역 내에 모든 별을 포함하는 배열을 생성합니다"
type: docs
weight: 40
url: /ko/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

주어진 범위 내에 있는 별 배열을 생성합니다.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| rect | Extent | 지정된 영역 (see [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | 다각형 생성 옵션 (see [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### 반환 값

별 배열 (see enumeration of [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 별의 수는 1보다 커야 합니다. |
| NullReferenceException | Extent는 값이 있어야 합니다 (NULL이면 안 됩니다) |
| ArgumentException | 최소 길이와 최대 길이는 서로 다르고 3보다 커야 합니다 |
| ArgumentException | 최대 길이는 최소 길이보다 커야 합니다 |

### 또 보기

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


