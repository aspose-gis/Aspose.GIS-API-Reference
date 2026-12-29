---
title: "NumericFormat.Flat"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "NumericFormat 메서드. 숫자를 과학적 표기 없이 고정소수점 텍스트로 변환합니다."
type: docs
weight: 20
url: /ko/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

숫자를 과학적 표기 없이 고정 소수점 텍스트로 변환합니다.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| significantDigits | Int32 | 유효 숫자의 개수. 사용 가능한 최대 정밀도는 "308"입니다. |

### 반환 값

반올림 정밀도 지정자.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 유효 숫자의 개수가 0보다 작거나 308보다 큽니다. |

## 비고

내부적으로 코드는 WKT용 숫자 문자열을 다음과 같이 생성합니다: coordinate.ToString(\"0.##..\", CultureInfo.InvariantCulture) 결정.

### 또 보기

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


