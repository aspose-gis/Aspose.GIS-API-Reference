---
title: "GeographicDatum.GeographicDatum"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GeographicDatum 생성자. 새 인스턴스를 생성합니다"
type: docs
weight: 10
url: /ko/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

새 인스턴스를 생성합니다.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 이름 | String | 이 기준점의 이름. |
| ellipsoid | Ellipsoid | 이 기준점의 타원체. null일 수 없습니다. |
| toWgs84Parameters | BursaWolfParameters | bursa wolf 공식에 제공될 수 있는 매개변수로, 이 기준점의 좌표를 WGS84 기준점의 좌표로 변환합니다. 이 기준점이 WGS84와 가깝고 변환이 필요하지 않은 경우, 모든 값이 0으로 설정된 bursa wolf 매개변수를 전달하십시오. null인 경우, ToWgs84는 [`IsNull`](../../bursawolfparameters/isnull/) 매개변수로 설정됩니다. |
| 식별자 | 식별자 | 이 기준점의 식별자. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | ellipsoid이 null입니다. |

### 또 보기

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


