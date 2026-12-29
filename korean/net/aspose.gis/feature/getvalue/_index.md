---
title: "Feature.GetValue"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Feature 메서드. 속성의 값을 가져옵니다"
type: docs
weight: 30
url: /ko/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

속성 값을 가져옵니다.

```csharp
public object GetValue(string attributeName)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| attributeName | String | 속성의 이름입니다. |

### 반환 값

속성의 값.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 속성 이름이 `null`입니다. |
| ArgumentException | 이 레이어에 해당 이름의 속성이 존재하지 않습니다. |
| InvalidOperationException | 속성이 잠겨 있지 않습니다. |
| InvalidOperationException | 이 특성에 대해 이 속성의 값이 설정되지 않았습니다. |

## 비고

레이어가 해당 레이어에 정의된 모든 속성에 대한 값을 특징이 가질 것을 요구하지 않는 경우, 누락된 값을 요청할 때 이 메서드는 InvalidOperationException으로 실패할 수 있습니다. 이러한 레이어를 사용할 때는 [`GetValueOrDefault`](../getvalueordefault/) 사용을 고려하십시오.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

속성 값을 가져옵니다.

```csharp
public T GetValue<T>(string attributeName)
```

| 매개변수 | 설명 |
| --- | --- |
| T | 값에 대한 원하는 형식. |
| attributeName | 속성의 이름입니다. |

### 반환 값

속성의 값.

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

이 메서드는 값을 제네릭 타입 매개변수에서 요청된 유형으로 자동 변환합니다. 레이어가 해당 레이어에 정의된 모든 속성에 대한 값을 특징이 가질 것을 요구하지 않는 경우, 누락된 값을 요청할 때 이 메서드는 InvalidOperationException으로 실패할 수 있습니다. 이러한 레이어를 사용할 때는 [`GetValueOrDefault`](../getvalueordefault/) 사용을 고려하십시오.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


