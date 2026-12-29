---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystem 메서드. 복합 SRS를 생성합니다."
type: docs
weight: 340
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

복합 SRS를 생성합니다.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 이름 | String | 새 SRS의 이름. |
| head | SpatialReferenceSystem | 새 SRS의 헤드 SRS. |
| tail | SpatialReferenceSystem | 새 SRS의 테일 SRS. |
| 식별자 | 식별자 | SRS에 부착될 식별자. 식별자를 부착해도 다른 SRS 매개변수는 변경되지 않습니다. 식별자와 SRS 매개변수의 일관성을 보장하는 것은 여러분에게 달려 있습니다. |

### 반환 값

새 복합 SRS.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | *identifier* 를 제외한 모든 인수는 `null` 입니다. |
| InvalidOperationException | *head* 또는 *tail* 은 자체적으로 복합 SRS입니다. |

### 또 보기

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


