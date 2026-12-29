---
title: "PrecisionModel.Rounding"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "PrecisionModel 메서드. 반올림 정밀도 모델을 반환합니다. 반올림 정밀도 모델에 따라 제한된 자릿수만 의미가 있습니다"
type: docs
weight: 20
url: /ko/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

반올림 정밀도 모델을 반환합니다. 반올림 정밀도 모델에 따르면 제한된 수의 자릿수만 유효합니다.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| significantDigits | Int32 | 유효 자릿수. |

### 반환 값

반올림 정밀도 모델.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 유효 자릿수가 0보다 작거나 15보다 큽니다. |

## 비고

좌표에 적용될 때, 다음 코드를 사용하여 정밀도를 감소시킵니다:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### 또 보기

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


