---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystem 메서드. 사용자 지정 매개변수에서 투영된 SRS를 생성합니다"
type: docs
weight: 380
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

사용자 정의 매개변수에서 투영된 SRS를 생성합니다.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 매개변수 | ProjectedSpatialReferenceSystemParameters | 생성에 사용할 매개변수. |
| 식별자 | 식별자 | SRS에 부착될 식별자. 식별자를 부착해도 다른 SRS 매개변수는 변경되지 않습니다. 식별자와 SRS 매개변수의 일관성을 보장하는 것은 여러분에게 달려 있습니다. |

### 반환 값

새 투영된 SRS.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 매개변수의 기본 SRS는 `null`입니다. 매개변수의 투영 방법도 `null`입니다. |

### 또 보기

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


