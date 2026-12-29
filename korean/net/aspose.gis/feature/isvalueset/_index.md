---
title: "Feature.IsValueSet"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Feature 메서드. 이 Feature에 속성 값이 설정되어 있는지 확인합니다."
type: docs
weight: 90
url: /ko/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

이 피처에 속성 값이 설정되어 있는지 확인합니다.

```csharp
public bool IsValueSet(string attributeName)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| attributeName | String | 속성의 이름입니다. |

### 반환 값

`true`는 지정된 속성의 값이 설정된 경우; 그렇지 않으면 `false`.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 속성이 잠겨 있지 않습니다. |
| ArgumentException | 이 레이어에 해당 이름의 속성이 존재하지 않습니다. |
| ArgumentNullException | 속성 이름이 `null`입니다. |

### 또 보기

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


