---
title: "Projection.TryGetParameterValue"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Projection 메서드. 이 투영의 지정된 이름을 가진 매개변수를 가져옵니다. 해당 매개변수가 없으면 null을 반환합니다"
type: docs
weight: 60
url: /ko/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

이 투영의 지정된 이름을 가진 매개변수를 가져옵니다. 해당 매개변수가 없으면 `null`을 반환합니다.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 이름 | String | 매개변수 이름. |
| type | ParameterType | 매개변수 유형. 적용될 단위 계수를 정의합니다: 타입이 Linear이면 [`LinearParametersUnit`](../linearparametersunit/)가 적용 해제되고 결과는 미터 단위가 됩니다. 타입이 Angular이면 [`AngularParametersUnit`](../angularparametersunit/)가 적용 해제되고 결과는 라디안 단위가 됩니다. 타입이 Other인 경우 매개변수 값은 'as is' 그대로 반환됩니다. |

### 반환 값

지정된 이름을 가진 매개변수 또는 존재하지 않을 경우 `null`

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 null입니다. |

### 또 보기

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


