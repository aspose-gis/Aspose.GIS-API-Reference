---
title: "FeatureAttribute.DefaultValue"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FeatureAttribute 속성. 누락된 데이터를 나타내는 속성 값을 가져오거나 설정합니다."
type: docs
weight: 50
url: /ko/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

누락된 데이터를 나타내는 속성 값을 가져오거나 설정합니다.

```csharp
public object DefaultValue { get; set; }
```

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 속성이 잠겨 있습니다. |
| InvalidOperationException | 이 속성은 `null` 값을 허용하지 않습니다. |

## 비고

이 값은 속성이 `null` 값을 허용하지 않을 때 누락된 정보를 나타냅니다. `null` 값을 허용하는 속성의 경우 ([`CanBeNull`](../canbenull/) == `true`), `DefaultValue`는 명시적으로 변경되지 않는 한 `null`입니다.

### 또 보기

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


