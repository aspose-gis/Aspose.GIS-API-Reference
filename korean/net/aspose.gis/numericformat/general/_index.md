---
title: "NumericFormat.General"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "NumericFormat 메서드. 숫자의 유형과 정밀도 지정자가 존재하는지에 따라 고정소수점 또는 과학적 표기 중 더 간결한 형태로 숫자를 변환합니다. 사용을 권장합니다."
type: docs
weight: 30
url: /ko/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

숫자의 유형과 정밀도 지정자가 있는지에 따라 고정 소수점 또는 과학적 표기 중 더 간결한 형태로 변환합니다. 사용을 권장합니다.

```csharp
public static NumericFormat General(int precision = 0)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 정밀도 | Int32 | 정밀도는 결과 문자열에 나타날 수 있는 유효 숫자의 최대 개수를 정의합니다. 정밀도가 0이면 값 "15"가 사용됩니다. 사용 가능한 최대 정밀도는 "17"입니다. |

### 반환 값

일반 형식 지정자.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 유효 숫자의 개수가 0보다 작거나 17보다 많습니다. |

## 비고

내부적으로 코드는 WKT용 숫자 문자열을 다음과 같이 생성합니다: coordinate.ToString("G", CultureInfo.InvariantCulture).

### 또 보기

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


