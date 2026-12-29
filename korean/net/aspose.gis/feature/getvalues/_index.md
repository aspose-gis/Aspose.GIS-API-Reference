---
title: "Feature.GetValues"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Feature 메서드. 모든 속성의 값을 배열로 반환합니다"
type: docs
weight: 50
url: /ko/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

모든 속성의 값을 배열로 반환합니다.

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| values | Object[] | 속성 값을 복사할 배열입니다. |
| defaultValue | 객체 | 속성 값이 없거나 설정되지 않은 경우 반환할 값입니다. 기본값은 `null`입니다. 'unset'과 '`null`' 값을 구분하려면 'DBNull.Value' 사용을 고려하십시오. |

### 반환 값

복사된 속성 수입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| InvalidOperationException | 속성이 잠겨 있지 않습니다. |

## 비고

특성의 값 속성들이 매개변수로 전달된 values 배열에 복사됩니다. 값이 설정되지 않은 속성의 경우 지정된 'unsetValue' 매개변수가 반환됩니다.  values 배열의 길이는 특성의 속성 수와 일치할 필요가 없습니다. 배열 길이가 속성 수보다 크면 모든 속성 값이 배열에 복사되고, 작으면 배열 길이만큼의 속성 값만 배열에 복사되며, 복사는 순서 0인 속성 값부터 시작합니다.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


