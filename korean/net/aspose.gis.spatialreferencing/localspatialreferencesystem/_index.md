---
title: "클래스 LocalSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.LocalSpatialReferenceSystem 클래스. 로컬 SRS는 지구가 아닌 어떤 객체와 관련된 좌표를 나타냅니다."
type: docs
weight: 4630
url: /ko/net/aspose.gis.spatialreferencing/localspatialreferencesystem/
---
## LocalSpatialReferenceSystem class

지역 SRS는 지구가 아닌 특정 객체와 관련된 좌표를 사용합니다.

```csharp
public class LocalSpatialReferenceSystem : SpatialReferenceSystem
```

## 속성

| 이름 | 설명 |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | 이 SRS를 [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`IsCompound`](../spatialreferencesystem/iscompound/)을 사용하십시오. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | 이 SRS를 [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | 이 SRS를 [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/)으로 변환한 결과를 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| override [AsLocal](../../aspose.gis.spatialreferencing/localspatialreferencesystem/aslocal/) { get; } | 이 객체를 반환합니다. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | 이 SRS를 [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/)으로 변환한 결과를 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | 이 SRS를 [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/)으로 변환한 결과를 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/localspatialreferencesystem/dimensionscount/) { get; } | 이 SRS의 차원 수. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | 이 객체의 식별자가 EPSG 식별자인 경우 해당 코드를 반환합니다. 그렇지 않으면 -1을 반환합니다. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/geographicdatum/) { get; } | Local SRS에는 지리 기준이 없으므로 InvalidOperationException을 발생시킵니다. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasgeographicdatum/) { get; } | Local SRS에 지리 기준이 없으므로 `false`를 반환합니다. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasprimemeridian/) { get; } | Local SRS에 기본 자오선이 없으므로 `false`를 반환합니다. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | 이 식별 가능한 객체의 식별자. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | 이 SRS가 복합인지 여부를 반환합니다(두 개의 SRS가 결합된 경우). 복합 SRS에서 유효한 SRS 조합은 다음과 같습니다: Geographic SRS + Vertical SRS인 경우 복합 SRS의 유형은 Geographic이 됩니다. Projected SRS + Vertical SRS인 경우 복합 SRS의 유형은 Projected가 됩니다. 조합이 다르면 복합 SRS의 유형은 Unknown이 됩니다. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | 이 SRS가 단일인지 여부를 반환합니다(두 개의 SRS가 결합되지 않은 경우). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/)와 동일하지만 오류 메시지는 반환하지 않습니다. |
| [LocalDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/localdatum/) { get; } | 측정 방법을 설명하는 기준. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | 이 객체의 이름. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/primemeridian/) { get; } | Local SRS에 기본 자오선이 없으므로 InvalidOperationException을 발생시킵니다. |
| override [Type](../../aspose.gis.spatialreferencing/localspatialreferencesystem/type/) { get; } | Local을 반환합니다. |
| [Unit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/unit/) { get; } | 이 SRS의 단위. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | 이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환을 생성합니다. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | 이 SRS를 WKT 문자열로 표현한 결과를 반환합니다. 결과 WKT 문자열은 OGC 01-009 사양과 일치하며 일반적으로 \"WKT1\"이라고 명명됩니다. |
| override [GetAxis](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getaxis/)(int) | 차원을 설명하는 [`Axis`](../axis/)를 가져옵니다. |
| override [GetUnit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getunit/)(int) | 차원의 [`Unit`](./unit/)을 가져옵니다. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/localspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | 이 SRS가 다른 SRS와 동등한지 감지합니다. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | 이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환을 생성합니다. |
| override [Validate](../../aspose.gis.spatialreferencing/localspatialreferencesystem/validate/)(out string) | 이 SRS가 유효한지 판단합니다. 유효성 설명은 [`Validate`](../spatialreferencesystem/validate/)를 참조하십시오. |

### 또 보기

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


