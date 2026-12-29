---
title: "클래스 NumericFormat"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.NumericFormat 클래스. NumericFormat은 텍스트에서 일반 숫자 유형을 포맷하는 데 사용됩니다."
type: docs
weight: 3440
url: /ko/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat`은 텍스트에서 일반 숫자 유형을 포맷하는 데 사용됩니다.

```csharp
public abstract class NumericFormat
```

## 속성

| 이름 | 설명 |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | 숫자 값을 문자열로 변환한 후 동일한 숫자 값으로 다시 파싱될 수 있도록 변환하고 시도합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | 숫자를 과학적 표기 없이 고정 소수점 텍스트로 변환합니다. |
| static [General](../../aspose.gis/numericformat/general/)(int) | 숫자의 유형과 정밀도 지정자가 있는지에 따라 고정 소수점 또는 과학적 표기 중 더 간결한 형태로 변환합니다. 사용을 권장합니다. |

## 비고

`NumericFormat`에는 세 가지 유형이 있습니다: General - 고정 소수점 또는 과학적 표기. 일부 자릿수가 유효합니다. RoundTrip - 고정 소수점 또는 과학적 표기. 최대 자릿수가 유효합니다. Flat - 고정 소수점 표기. 일부 자릿수가 유효합니다.  `NumericFormat`은 [`IGeometry`](../../aspose.gis.geometries/igeometry/)에 [`AsText`](../../aspose.gis.geometries/igeometry/astext/)를 통해 설정할 수 있으며, 기하를 Well-Known Text (WKT) 표현으로 변환할 때 숫자 형식을 지정합니다.

### 또 보기

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


