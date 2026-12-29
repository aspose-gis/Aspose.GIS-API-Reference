---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystem 메서드. 로컬 공간 참조 시스템을 생성합니다"
type: docs
weight: 370
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

로컬 Spatial Reference System을 생성합니다.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 이름 | String | Spatial Reference System의 이름. |
| 기준점 | LocalDatum | SRS에서 사용할 기준점. |
| 단위 | Unit | SRS에서 사용할 단위. |
| 축 | ICollection`1 | SRS에서 사용할 축. 비어 있으면 안 됩니다. |
| 식별자 | 식별자 | SRS에 부착될 식별자. 식별자를 부착해도 다른 SRS 매개변수는 변경되지 않습니다. 식별자와 SRS 매개변수의 일관성을 보장하는 것은 여러분에게 달려 있습니다. |

### 반환 값

새 로컬 공간 참조 시스템.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 축은 최소 하나 이상이어야 합니다. |
| InvalidOperationException | *axises*가 비어 있습니다. |
| ArgumentNullException | 어떤 인수든, *identifier*를 제외하고는 null입니다. |

### 또 보기

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


