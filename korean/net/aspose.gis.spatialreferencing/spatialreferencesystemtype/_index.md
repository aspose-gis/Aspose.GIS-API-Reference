---
title: "열거형 SpatialReferenceSystemType"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType 열거형. 공간 참조 시스템의 유형을 나타냅니다."
type: docs
weight: 4720
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

공간 참조 시스템 유형을 나타냅니다.

```csharp
public enum SpatialReferenceSystemType
```

### 값

| 이름 | 값 | 설명 |
| --- | --- | --- |
| Unknown | `0` | 기본값입니다. 이것이 기본 SRS의 잘못된 조합을 가진 복합 SRS인 경우 [`Type`](../spatialreferencesystem/type/)에서 반환될 수 있습니다. [`IsCompound`](../spatialreferencesystem/iscompound/)을 참조하십시오. |
| Geographic | `1` | 지리적 SRS는 각도 경도와 각도 위도를 기반으로 합니다. 지리적 SRS는 [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/)으로 [`AsGeographic`](../spatialreferencesystem/asgeographic/) 메서드를 통해 변환될 수 있습니다. |
| Geocentric | `2` | 지구 중심 SRS는 원점이 지구 중심에 있는 3차원 직교 SRS입니다. 지구 중심 SRS는 [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/)으로 [`AsGeocentric`](../spatialreferencesystem/asgeocentric/) 메서드를 통해 변환될 수 있습니다. |
| Projected | `3` | 투영 SRS는 선형 X와 선형 Y를 기반으로 합니다. 이는 지리적 SRS에 투영을 적용한 결과입니다. 투영 SRS는 [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/)으로 [`AsProjected`](../spatialreferencesystem/asprojected/) 메서드를 통해 변환될 수 있습니다. |
| Vertical | `4` | 수직 SRS는 선형 높이 좌표를 설명합니다. 수직 SRS는 [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/)으로 [`AsVertical`](../spatialreferencesystem/asvertical/) 메서드를 통해 변환될 수 있습니다. |
| Local | `5` | 로컬 SRS는 좌표를 지구가 아닌 어떤 객체에 연결합니다. 로컬 SRS는 [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/)으로 [`AsLocal`](../spatialreferencesystem/aslocal/) 메서드를 통해 변환될 수 있습니다. |

### 또 보기

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


