---
title: "Feature.GetValueOrDefault"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Feature 메서드. 속성의 값을 가져오며, 값이 설정되지 않았거나 null인 경우 DefaultValue를 반환합니다."
type: docs
weight: 40
url: /ko/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

속성의 값을 가져오거나, 값이 설정되지 않았거나 `null`인 경우 [`DefaultValue`](../../featureattribute/defaultvalue/)를 반환합니다.

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

이 메서드는 값을 자동으로 제네릭 형식 매개변수에 요청된 형식으로 변환합니다.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

속성의 값을 가져오거나, 값이 설정되지 않았거나 `null`인 경우 [`DefaultValue`](../../featureattribute/defaultvalue/)를 반환합니다.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| attributeName | String | 속성의 이름입니다. |
| defaultValue | 객체 | 속성 값이 누락된 경우 반환할 값입니다. 기본값은 `null`입니다. |

### 반환 값

속성의 값.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 속성 이름이 `null`입니다. |
| ArgumentException | 이 레이어에 해당 이름의 속성이 존재하지 않습니다. |
| InvalidOperationException | 속성이 잠겨 있지 않습니다. |
| InvalidOperationException | 이 특성에 대해 이 속성의 값이 설정되지 않았습니다. |

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

속성의 값을 가져오거나, 값이 설정되지 않았거나 `null`인 경우 [`DefaultValue`](../../featureattribute/defaultvalue/)를 반환합니다.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| 매개변수 | 설명 |
| --- | --- |
| T | 값에 대한 원하는 형식. |
| attributeName | 속성의 이름입니다. |
| defaultValue | 속성 값이 누락된 경우 반환할 값입니다. |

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

이 메서드는 값을 자동으로 제네릭 형식 매개변수에 요청된 형식으로 변환합니다.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


