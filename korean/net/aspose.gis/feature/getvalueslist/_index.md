---
title: "Feature.GetValuesList"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Feature 메서드. 속성 시퀀스의 값을 리스트로 가져옵니다."
type: docs
weight: 70
url: /ko/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

속성 시퀀스의 값을 리스트로 가져옵니다.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| 매개변수 | 설명 |
| --- | --- |
| T | 값에 대한 원하는 타입. |
| attributeName | 속성의 이름입니다. |
| separator | 시퀀스의 속성 이름과 인덱스 값을 구분하는 데 사용되는 문자열. |
| count | 반환할 값의 개수 (누락된 값은 null로 채워짐) |

### 반환 값

시퀀스 인덱스 값에 따라 이름이 다른 속성들의 값 리스트.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 속성 이름이 `null`입니다. |
| ArgumentException | 이 레이어에 해당 이름의 속성이 존재하지 않습니다. |
| InvalidOperationException | 속성이 잠겨 있지 않습니다. |
| InvalidOperationException | 이 특성에 대해 이 속성의 값이 설정되지 않았습니다. |
| InvalidCastException | 요청된 타입이 IConvertible를 구현하지 않습니다. |
| InvalidCastException | 속성의 값이 `null`이지만, 요청된 타입은 값 타입입니다. |
| FormatException | 값의 형식이 올바르지 않아 변환에 실패했습니다. |
| OverflowException | 오버플로우로 인해 변환에 실패했습니다. |

## 비고

이 메서드는 단일 값을 가져오기 위해 [`GetValue`](../getvalue/)를 사용합니다. 따라서 이 메서드는 제네릭 타입 매개변수에서 요청된 타입으로 값을 자동으로 변환합니다. 인덱스 0의 속성을 찾을 수 없으면 ArgumentException이 발생합니다.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


