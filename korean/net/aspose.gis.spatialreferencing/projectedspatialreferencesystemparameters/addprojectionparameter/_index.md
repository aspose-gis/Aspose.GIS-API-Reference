---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "ProjectedSpatialReferenceSystemParameters 메서드. 이 SRS에 투영 매개변수를 추가합니다. 동일한 이름의 매개변수가 이미 추가된 경우 업데이트합니다."
type: docs
weight: 100
url: /ko/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

이 SRS에 투영 매개변수를 추가합니다. 동일한 이름의 매개변수가 이미 추가된 경우 업데이트합니다.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| parameterName | String | 투영 매개변수의 이름. |
| value | Double | 값의 단위는 [`LinearUnit`](../linearunit/) 또는 [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/)의 [`Base`](../base/)이어야 합니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | *parameterName*은 null입니다. |

### 또 보기

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


