---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystem 메서드. WKT WellKnown Text 문자열을 기반으로 새로운 SpatialReferenceSystem을 생성합니다"
type: docs
weight: 20
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

`SpatialReferenceSystem`을 WKT(Well-Known Text) 문자열을 기반으로 새로 생성합니다.

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| wkt | String | WKT 문자열. |

### 반환 값

새 `SpatialReferenceSystem`.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| FormatException | wkt 값들의 계층 구조, 순서 또는 유형이 잘못되었습니다. |
| NotSupportedException | WKT 루트 요소가 지원되지 않습니다(예: FITTED_CS). |

### 또 보기

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


