---
title: "클래스 JoinOptions"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Relationship.Joins.JoinOptions 클래스. 레이어 결합 옵션"
type: docs
weight: 3930
url: /ko/net/aspose.gis.relationship.joins/joinoptions/
---
## JoinOptions class

레이어 조인을 위한 옵션.

```csharp
public class JoinOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [JoinOptions](joinoptions/)() | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [ConditionComparer](../../aspose.gis.relationship.joins/joinoptions/conditioncomparer/) { get; set; } | 두 레이어의 피처가 쿼리에서 어떻게 관련되는지를 정의하며, 피처 값 비교에 사용할 논리를 지정합니다. |
| [JoinAttributeName](../../aspose.gis.relationship.joins/joinoptions/joinattributename/) { get; set; } | 조인된 레이어의 속성 이름을 지정합니다. 해당 값은 [`ConditionComparer`](./conditioncomparer/)에 사용됩니다. |
| [JoinAttributeNames](../../aspose.gis.relationship.joins/joinoptions/joinattributenames/) { get; set; } | 조인할 속성 이름 목록을 지정합니다. `null`이거나 비어 있는 경우, 조인된 레이어의 모든 속성이 조인됩니다. |
| [JoinedAttributesPrefix](../../aspose.gis.relationship.joins/joinoptions/joinedattributesprefix/) { get; set; } | 조인된 속성 이름에 대한 접두사 문자열을 지정합니다. 기본값은 "joined_"입니다. |
| [TargetAttributeName](../../aspose.gis.relationship.joins/joinoptions/targetattributename/) { get; set; } | 주 레이어의 속성 이름을 지정합니다. 해당 값은 [`ConditionComparer`](./conditioncomparer/)에 사용됩니다. |

### 또 보기

* namespace [Aspose.Gis.Relationship.Joins](../../aspose.gis.relationship.joins/)
* assembly [Aspose.GIS](../../)


