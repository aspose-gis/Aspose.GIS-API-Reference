---
title: "GeoGenerator.ProduceLines"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GeoGenerator 메서드. 지정된 범위 내에서 무작위 항목을 지정된 수만큼 포함하는 새로운 ILineString 열거자를 생성합니다."
type: docs
weight: 10
url: /ko/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

주어진 개수의 무작위 항목을 포함하는 새로운 ILineString 열거자를 생성합니다. 모든 항목은 지정된 범위 내에 있습니다.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| rect | Extent | 지정된 영역 (see [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | 라인 생성 옵션 (see [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### 반환 값

라인 배열 (see enumeration of [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 라인 수는 1보다 커야 합니다. |
| NullReferenceException | Extent는 값이 있어야 합니다 (NULL이면 안 됩니다) |

### 또 보기

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


