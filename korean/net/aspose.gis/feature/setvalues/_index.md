---
title: "Feature.SetValues"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Feature 메서드. 모든 속성에 대한 새 값을 설정합니다. 한 번의 호출로 값을 설정을 간소화하려면 CopyValues 메서드 사용을 고려하십시오."
type: docs
weight: 120
url: /ko/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

모든 속성에 대한 새 값을 설정합니다. 한 번의 호출로 값을 설정을 간소화하려면 [`CopyValues`](../copyvalues/) 메서드 사용을 고려하십시오.

```csharp
public int SetValues(object[] values)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| values | Object[] | 새 값들의 배열. |

### 반환 값

설정된 속성 값의 수.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`일 수 없습니다. |
| ArgumentException | 이 레이어에 해당 이름의 속성이 존재하지 않습니다. |
| InvalidOperationException | 속성이 잠겨 있지 않습니다. |
| InvalidCastException | 값의 형식이 IConvertible를 구현하지 않습니다. |
| FormatException | 값의 형식이 올바르지 않아 변환에 실패했습니다. |
| OverflowException | 오버플로우로 인해 변환에 실패했습니다. |

## 비고

이 메서드는 각 값을 자동으로 속성의 형식으로 변환합니다. 값 배열의 길이는 기능의 속성 수와 일치할 필요가 없습니다. 배열 길이가 속성 수보다 크면 모든 배열 값이 속성에 복사됩니다; 작으면 배열 길이만큼의 값만 속성에 복사되며, 속성 값의 순서 0부터 시작합니다.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


