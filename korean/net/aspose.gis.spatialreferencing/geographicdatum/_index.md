---
title: "클래스 GeographicDatum"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.GeographicDatum 클래스. 지리 기준은 경도와 위도를 지구상의 특정 위치와 연결합니다."
type: docs
weight: 4570
url: /ko/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

지리 기준은 경도와 위도를 지구상의 특정 위치와 연결합니다.

```csharp
public class GeographicDatum : IdentifiableObject
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | ETRS 89 기준. |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | NAD 83 기준. |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | OSGB 1936 기준. |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | WGS 72 기준. |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | WGS 84 기준. |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | 타원체는 이 기준에서 지구를 근사하는 데 사용됩니다. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | 이 객체의 식별자가 EPSG 식별자인 경우 해당 코드를 반환합니다. 그렇지 않으면 -1을 반환합니다. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | 이 식별 가능한 객체의 식별자. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | 이 객체의 이름. |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | BursaWolfParamters는 이 기준의 좌표를 WGS84 기준의 좌표로 변환하는 데 사용할 수 있습니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | 두 기준이 동등한지 판단합니다. 동등한 기준의 동일한 좌표는 지구상의 같은 위치와 일치합니다. 동등한 기준의 일부 매개변수는 다를 수 있으며, 예를 들어 [`Name`](../identifiableobject/name/)이 있습니다. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | 두 기준이 동등한지 판단합니다. 동등한 기준의 동일한 좌표는 지구상의 같은 위치와 일치합니다. 동등한 기준의 일부 매개변수는 다를 수 있으며, 예를 들어 [`Name`](../identifiableobject/name/)이 있습니다. |

### 또 보기

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


