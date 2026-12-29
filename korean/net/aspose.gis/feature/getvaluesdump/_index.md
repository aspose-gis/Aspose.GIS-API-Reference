---
title: "Feature.GetValuesDump"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Feature 메서드. 모든 속성의 값을 배열로 반환합니다. 추가 메모리 할당을 피하려면 GetValues 메서드 사용을 고려하십시오."
type: docs
weight: 60
url: /ko/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

모든 속성의 값을 배열로 반환합니다. 추가 메모리 할당을 피하려면 [`GetValues`](../getvalues/) 메서드 사용을 고려하십시오.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| defaultValue | 객체 | 속성 값이 없거나 설정되지 않은 경우 반환할 값입니다. 기본값은 `null`입니다. 'unset'과 '`null`' 값을 구분하려면 'DBNull.Value' 사용을 고려하십시오. |

### 반환 값

속성 값을 복사할 새로운 배열.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| InvalidOperationException | 속성이 잠겨 있지 않습니다. |

## 비고

특성의 값 속성들이 매개변수로 전달된 values 배열에 복사됩니다. 값이 설정되지 않은 속성에 대해서는 지정된 'unsetValue' 매개변수가 반환됩니다.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


