---
title: "클래스 PrecisionModel"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.PrecisionModel 클래스. PrecisionModel은 좌표의 유효 숫자 자릿수를 지정합니다"
type: docs
weight: 3700
url: /ko/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel`은 좌표의 유효 숫자 자릿수를 지정합니다.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## 속성

| 이름 | 설명 |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | 정확한 정밀도 모델을 반환합니다. 정확한 정밀도 모델에 따르면 double 값의 모든 자릿수가 유효합니다. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | 이 정밀도 모델이 정확한지 여부를 나타내는 값을 가져옵니다. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | 이 정밀도 모델이 반올림인지 여부를 나타내는 값을 가져옵니다. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | 반올림인 경우 정밀도 모델의 유효 숫자 자릿수를 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | 반올림 정밀도 모델을 반환합니다. 반올림 정밀도 모델에 따르면 제한된 수의 자릿수만 유효합니다. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | 현재 객체가 동일한 유형의 다른 객체와 같은지 여부를 나타냅니다. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | 현재 객체가 동일한 유형의 다른 객체와 같은지 여부를 나타냅니다. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | 기본 해시 함수로 사용됩니다. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | 연산자 ==를 구현합니다. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | 연산자 !=를 구현합니다. |

## 비고

PrecisionModel에는 두 가지 유형이 있습니다: 정확한 `PrecisionModel`(모든 자릿수가 유효); 반올림 `PrecisionModel`(일부 자릿수가 유효). `PrecisionModel`은 기하를 쓰거나 읽을 때 좌표를 반올림하기 위해 [`VectorLayer`](../vectorlayer/)에 [`DriverOptions`](../driveroptions/)를 통해 설정할 수 있습니다.

### 또 보기

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


