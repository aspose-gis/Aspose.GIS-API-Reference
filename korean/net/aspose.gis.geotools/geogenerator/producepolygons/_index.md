---
title: "GeoGenerator.ProducePolygons"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GeoGenerator 메서드. 지정된 범위 내에서 무작위 항목을 지정된 수만큼 포함하는 새로운 IPolygon 열거자를 생성합니다."
type: docs
weight: 30
url: /ko/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

주어진 개수의 무작위 항목을 포함하는 새로운 IPolygon 열거자를 생성합니다. 모든 항목은 지정된 범위 내에 있습니다.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| rect | Extent | 지정된 영역 (see [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | 폴리곤 생성 옵션 (see [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### 반환 값

폴리곤 배열 (see enumeration of [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 폴리곤 수는 1보다 커야 합니다. |
| NullReferenceException | Extent는 값이 있어야 합니다 (NULL이면 안 됩니다) |
| ArgumentException | 최소 길이와 최대 길이는 서로 다르고 0보다 커야 합니다. |
| ArgumentException | 최대 길이는 최소 길이보다 커야 합니다 |

### 또 보기

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


