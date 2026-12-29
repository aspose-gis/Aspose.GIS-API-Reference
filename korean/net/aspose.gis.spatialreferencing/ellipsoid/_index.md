---
title: "클래스 Ellipsoid"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.Ellipsoid 클래스. Ellipsoid은 지구를 근사하는 타원을 나타냅니다."
type: docs
weight: 4520
url: /ko/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

타원체는 지구를 근사하는 타원체를 나타냅니다.

```csharp
public class Ellipsoid : IdentifiableObject
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | 새 Ellipsoid을 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Airy 타원. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | GRS 1980 타원. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | WGS 72 타원. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | WGS 84 타원. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | 이 객체의 식별자가 EPSG 식별자인 경우 해당 코드를 반환합니다. 그렇지 않으면 -1을 반환합니다. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | 이 식별 가능한 객체의 식별자. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | 타원의 역편평률. 구인 경우 0입니다. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | 이 타원이 구인지 감지합니다. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | 타원이 유효한지 감지합니다: 장축이 0보다 크고 역편평률이 양수이거나 0과 같습니다. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | 이 객체의 이름. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | 타원의 장축. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | 타원의 단축. 구인 경우 장축과 같습니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | 두 타원이 동등한지 판단합니다. 타원 A가 타원 B와 동등하면 장축과 역편평률이 동일합니다. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | 두 타원이 동등한지 판단합니다. 타원 A가 타원 B와 동등하면 장축과 역편평률이 동일합니다. |

### 또 보기

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


