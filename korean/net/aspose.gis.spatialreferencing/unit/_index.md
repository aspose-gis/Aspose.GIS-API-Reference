---
title: "클래스 Unit"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.Unit 클래스. 측정 단위를 나타냅니다."
type: docs
weight: 4740
url: /ko/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

측정 단위를 나타냅니다.

```csharp
public class Unit : IdentifiableObject
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | 도(degree)를 나타내는 단위를 가져옵니다. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | 미터(meter)를 나타내는 단위를 가져옵니다. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | 라디안(radian)을 나타내는 단위를 가져옵니다. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | 이 객체의 식별자가 EPSG 식별자인 경우 해당 코드를 반환합니다. 그렇지 않으면 -1을 반환합니다. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | 길이 단위인 경우 미터로 변환하는 계수이며, 각도 단위인 경우 라디안으로 변환하는 계수입니다. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | 이 식별 가능한 객체의 식별자. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | 이 객체의 이름. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | 이 인스턴스가 설명하는 단위로 인수를 변환합니다. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | 이 인스턴스가 설명하는 단위에서 라디안 또는 미터로 인수를 변환합니다. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |

### 또 보기

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


