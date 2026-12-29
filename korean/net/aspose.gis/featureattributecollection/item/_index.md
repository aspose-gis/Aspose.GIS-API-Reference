---
title: "FeatureAttributeCollection.Item"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FeatureAttributeCollection 속성. 지정된 인덱스의 FeatureAttribute를 가져오거나 설정합니다"
type: docs
weight: 30
url: /ko/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

지정된 인덱스에서 [`FeatureAttribute`](../../featureattribute/)을 가져오거나 설정합니다.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| 매개변수 | 설명 |
| --- | --- |
| 인덱스 | 가져오거나 설정할 속성의 0부터 시작하는 인덱스입니다. |

### 반환 값

지정된 인덱스에 있는 속성입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 인덱스가 범위를 벗어났습니다. |
| InvalidOperationException | 잠긴 컬렉션을 수정하려고 시도했습니다. |

### 또 보기

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

지정된 이름을 가진 [`FeatureAttribute`](../../featureattribute/)을 가져오거나 설정합니다.

```csharp
public FeatureAttribute this[string name] { get; }
```

| 매개변수 | 설명 |
| --- | --- |
| 이름 | 속성들의 이름입니다. |

### 반환 값

지정된 이름을 가진 속성이며, 찾을 수 없으면 `null`입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 속성 이름이 `null`입니다. |

### 또 보기

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


