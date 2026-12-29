---
title: "클래스 Projection"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.Projection 클래스. 경도와 위도를 x y로 변환하는 매개변수를 가진 투영 방법을 나타냅니다."
type: docs
weight: 4690
url: /ko/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

매개변수를 가진 투영 방법을 나타내며, (경도, 위도)를 (x, y)로 변환합니다.

```csharp
public class Projection : IdentifiableObject
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | 각도 매개변수에 사용되는 단위. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | 이 객체의 식별자가 EPSG 식별자인 경우 해당 코드를 반환합니다. 그렇지 않으면 -1을 반환합니다. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | 이 식별 가능한 객체의 식별자. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | 선형 매개변수에 사용되는 단위. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | 이 객체의 이름. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | 이 투영에 제공된 매개변수 이름들의 열거 가능한 컬렉션을 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | 이 투영의 지정된 이름을 가진 매개변수를 가져옵니다. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | 두 투영이 동등한지 판단합니다. 동등한 투영은 (경도, 위도)를 (x, y)로 동일하게 매핑합니다. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | 이 투영의 지정된 이름을 가진 매개변수를 가져옵니다. 해당 매개변수가 없으면 `null`을 반환합니다. |

### 또 보기

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


