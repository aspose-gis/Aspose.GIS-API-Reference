---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystem 메서드. 수직 SRS를 생성합니다"
type: docs
weight: 390
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

수직 SRS를 생성합니다.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 이름 | String | SRS의 이름. `null`인 경우. |
| verticalDatum | VerticalDatum | SRS에서 사용할 기준점. |
| verticalUnit | Unit | SRS에서 사용할 단위. `null`인 경우, [`Meter`](../../unit/meter/)가 사용됩니다. |
| verticalAxis | 축 | SRS에서 사용할 "up" 또는 "down" 방향의 축. `null`인 경우, 위쪽 방향의 축이 사용됩니다. |
| 식별자 | 식별자 | SRS에 부착될 식별자. 식별자를 부착해도 다른 SRS 매개변수는 변경되지 않습니다. 식별자와 SRS 매개변수의 일관성을 보장하는 것은 여러분에게 달려 있습니다. |

### 반환 값

새로운 수직 SRS.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | *verticalAxis* 방향이 up 또는 down이 아닙니다. |
| ArgumentNullException | 필수 매개변수 중 일부가 null입니다. |

### 또 보기

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


