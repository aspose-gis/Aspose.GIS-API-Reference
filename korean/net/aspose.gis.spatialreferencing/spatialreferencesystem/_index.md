---
title: "클래스 SpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystem 클래스. 공간 참조 시스템은 좌표를 지구상의 위치에 매핑합니다. 다양한 유형의 SRS가 있으며 Type을 참조하십시오. 또한 SRS 유형이 Geographic 또는 Projected인 경우 SRS는 복합 또는 단일일 수 있으며 IsCompound을 참조하십시오."
type: docs
weight: 4700
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

공간 참조 시스템은 좌표를 지구상의 위치에 매핑합니다. 다양한 유형의 SRS가 있으며, [`Type`](./type/)을 참조하십시오. 또한 SRS 유형이 Geographic 또는 Projected인 경우 SRS는 복합 또는 단일일 수 있으며, [`IsCompound`](./iscompound/)을 참조하십시오.

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## 속성

| 이름 | 설명 |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | 이 SRS를 [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`IsCompound`](./iscompound/)을 사용하십시오. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | 이 SRS를 [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`Type`](./type/)을 사용하십시오. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | 이 SRS를 [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`Type`](./type/)을 사용하십시오. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | 이 SRS를 [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`Type`](./type/)을 사용하십시오. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | 이 SRS를 [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`Type`](./type/)을 사용하십시오. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | 이 SRS를 [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`Type`](./type/)을 사용하십시오. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | 이 SRS의 차원 수를 반환합니다. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | 이 객체의 식별자가 EPSG 식별자인 경우 해당 코드를 반환합니다. 그렇지 않으면 -1을 반환합니다. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | 이 SRS의 지리적 기준점을 반환합니다. |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | 이 SRS에 지리 기준이 있는지 결정합니다. 이는 모든 Geographic, Projected 및 Geocentric SRS에 대해 true입니다. |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | 이 SRS에 기준 자오선이 있는지 반환합니다. 이는 모든 Geographic, Projected 및 Geocentric SRS에 대해 true입니다. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | 이 식별 가능한 객체의 식별자. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | 이 SRS가 복합인지 여부를 반환합니다(두 개의 SRS가 결합된 경우). 복합 SRS에서 유효한 SRS 조합은 다음과 같습니다: Geographic SRS + Vertical SRS인 경우 복합 SRS의 유형은 Geographic이 됩니다. Projected SRS + Vertical SRS인 경우 복합 SRS의 유형은 Projected가 됩니다. 조합이 다르면 복합 SRS의 유형은 Unknown이 됩니다. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | 이 SRS가 단일인지 여부를 반환합니다(두 개의 SRS가 결합되지 않은 경우). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](./validate/)와 동일하지만 오류 메시지를 반환하지 않습니다. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | 이 객체의 이름. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | 이 SRS의 기준 자오선을 반환합니다. |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | 이 SRS의 유형을 가져옵니다. [`SpatialReferenceSystemType`](../spatialreferencesystemtype/)을(를) 참조하십시오. |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | ETRS 89 (EPSG:4258) 공간 참조 시스템. |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | ETRS 89 / ETRS Lambert Azimuthal Equal Area (EPSG:3035) 공간 참조 시스템. |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | ETRS 89 / Lambert Conformal Conic (EPSG:3034) 공간 참조 시스템. |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | NAD 83 (EPSG:4269) 공간 참조 시스템. |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | OSGB 36 (EPSG:4277) 공간 참조 시스템. |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | OSGB 36 / British National Grid (EPSG:27700) 공간 참조 시스템. |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | Web Mercator (EPSG:3857) 공간 참조 시스템. |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | WGS 72 (EPSG:4322) 공간 참조 시스템. |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | WGS 84 (EPSG:4326) 공간 참조 시스템. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | 지정된 EPSG 코드를 기반으로 공간 참조 시스템을 생성합니다. |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | `SpatialReferenceSystem`을 WKT(Well-Known Text) 문자열을 기반으로 새로 생성합니다. |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | 이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환을 생성합니다. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | 이 SRS를 WKT 문자열로 표현한 결과를 반환합니다. 결과 WKT 문자열은 OGC 01-009 사양과 일치하며 일반적으로 \"WKT1\"이라고 명명됩니다. |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | 차원을 설명하는 [`Axis`](../axis/)를 가져옵니다. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | 차원의 [`Unit`](../unit/)을 가져옵니다. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | 이 SRS가 다른 SRS와 동등한지 감지합니다. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | 이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환을 생성합니다. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | 이 SRS가 유효한지 확인합니다. |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | 복합 SRS를 생성합니다. |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | 사용자 정의 매개변수에서 지구 중심 SRS를 생성합니다. |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | 사용자 정의 매개변수에서 지리적 SRS를 생성합니다. |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | 로컬 Spatial Reference System을 생성합니다. |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | 사용자 정의 매개변수에서 투영된 SRS를 생성합니다. |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | 수직 SRS를 생성합니다. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | 두 SRS가 동등한지 판단합니다. 동등한 SRS의 동일한 좌표는 지구상의 같은 위치와 일치합니다. 동등한 SRS의 일부 매개변수는 다를 수 있으며, 예를 들어 [`Name`](../identifiableobject/name/)이 있습니다. |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | 지정된 EPSG 코드를 기반으로 공간 참조 시스템을 생성합니다. |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | `SpatialReferenceSystem`을 WKT(Well-Known Text) 문자열을 기반으로 새로 생성합니다. |

### 또 보기

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


