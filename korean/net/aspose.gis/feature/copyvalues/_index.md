---
title: "Feature.CopyValues"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Feature 메서드. 다른 특징에서 속성 값을 복사합니다."
type: docs
weight: 20
url: /ko/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

다른 피처에서 속성 값을 복사합니다.

```csharp
public void CopyValues(Feature inputFeature)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| inputFeature | Feature | 값을 복사할 Feature. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 이 레이어에 해당 이름의 속성이 존재하지 않습니다. |
| InvalidOperationException | 속성이 잠겨 있지 않습니다. |
| InvalidOperationException | 입력 값이 null이며 이 Feature의 속성은 null일 수 없습니다. |
| [GisException](../../gisexception/) | 속성이 동일한 이름을 가지고 있지만 Feature들 간에 데이터 유형이 다릅니다. |

## 비고

이 메서드는 일치하는 이름을 가진 속성만 복사합니다.

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


