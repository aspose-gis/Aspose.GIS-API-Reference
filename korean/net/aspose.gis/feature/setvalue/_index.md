---
title: "Feature.SetValue"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Feature 메서드. 속성의 새 값을 설정합니다."
type: docs
weight: 100
url: /ko/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

속성의 새 값을 설정합니다.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| 매개변수 | 설명 |
| --- | --- |
| T | 값의 타입. |
| attributeName | 속성의 이름입니다. |
| 값 | 속성의 값. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 속성 이름이 `null`입니다. |
| ArgumentException | 이 레이어에 해당 이름의 속성이 존재하지 않습니다. |
| InvalidOperationException | 속성이 잠겨 있지 않습니다. |
| InvalidCastException | 값의 형식이 IConvertible를 구현하지 않습니다. |
| FormatException | 값의 형식이 올바르지 않아 변환에 실패했습니다. |
| OverflowException | 오버플로우로 인해 변환에 실패했습니다. |

## 비고

이 메서드는 값을 자동으로 속성의 형식으로 변환합니다.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


