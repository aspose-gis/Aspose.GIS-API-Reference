---
title: "클래스 ProjectedSpatialReferenceSystemParameters"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters 클래스. 투영된 SRS를 만들기 위한 매개변수입니다. 일부 매개변수는 기본값을 가지고 있습니다. 일부 매개변수는 합리적인 기본값을 가지고 있어 별도로 할당할 필요가 없습니다. 해당 매개변수에 null을 할당하면 기본값이 사용됩니다. ProjectionMethodName 및 Base은 기본값이 없으며 이 속성에 null이 아닌 값을 할당해야 합니다."
type: docs
weight: 4680
url: /ko/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

투영된 SRS를 만들기 위한 매개변수입니다. 일부 매개변수는 기본값을 가지고 있습니다. 일부 매개변수는 합리적인 기본값을 가지고 있어 별도로 할당할 필요가 없습니다. 해당 매개변수에 `null`을 할당하면 기본값이 사용됩니다. [`ProjectionMethodName`](./projectionmethodname/) 및 [`Base`](./base/)은 기본값이 없으며, 이 속성에 null이 아닌 값을 할당해야 합니다.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | 축의 순서입니다. 기본값은 XY입니다. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | 기본 지리적 SRS(투영이 적용되는 SRS). 유효한 SRS를 만들려면 이 속성을 `null`이 아닌 값으로 반드시 설정해야 하며, 이 속성에는 기본값이 없습니다. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | 이 SRS에서 사용할 단위입니다. 기본값은 [`Meter`](../unit/meter/)입니다. |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | 투영된 SRS의 이름입니다. 기본값은 "Unnamed"입니다. |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | 투영 방법의 식별자입니다. 기본값이 없으며, 투영에 식별자를 연결하려면 이 매개변수를 `null`이 아닌 값으로 설정할 수 있습니다. 이렇게 설정하면 식별자가 일관된 투영 방법 이름과 일치하도록 보장해야 합니다(이 속성을 설정해도 투영 방법 이름은 변경되지 않습니다). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | 투영 방법의 이름입니다. 기본값이 없으며, 투영 이름이 없는 투영 SRS는 쓸모가 없으므로 이 매개변수를 `null`이 아닌 값으로 반드시 설정해야 합니다. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | X(수평) 차원을 설명하는 축입니다. 기본값은 동쪽 방향 축입니다. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Y(수직) 차원을 설명하는 축입니다. 기본값은 북쪽 방향 축입니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | 이 SRS에 투영 매개변수를 추가합니다. 동일한 이름의 매개변수가 이미 추가된 경우 업데이트합니다. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | 지정된 이름의 투영 매개변수를 가져옵니다. |

### 또 보기

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


