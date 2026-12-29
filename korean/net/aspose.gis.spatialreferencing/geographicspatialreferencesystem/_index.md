---
title: "클래스 GeographicSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem 클래스. 지리적 SRS는 경도와 위도를 기반으로 하는 SRS입니다. 지리적 SRS는 2차원일 수도 있고 3차원일 수도 있습니다. 지리적 SRS가 3차원인 경우 실제로는 2차원 지리적 SRS와 수직 SRS로 구성된 복합 SRS입니다."
type: docs
weight: 4580
url: /ko/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

지리적 SRS는 경도와 위도를 기반으로 하는 SRS입니다. 지리적 SRS는 2차원 또는 3차일 수 있습니다. 지리적 SRS가 3차원인 경우, 실제로는 2차원 SRS와 수직 SRS로 구성된 복합 SRS입니다.

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## 속성

| 이름 | 설명 |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | 이 SRS에서 각도 차원에 사용되는 단위. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | 이 SRS를 [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`IsCompound`](../spatialreferencesystem/iscompound/)을 사용하십시오. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | 이 SRS를 [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | 이 값을 반환합니다. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | 이 SRS를 [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/)으로 변환한 결과를 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | 이 SRS를 [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/)으로 변환한 결과를 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | 이 SRS를 [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/)으로 변환한 결과를 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | 이 SRS의 축 순서입니다. 이 SRS가 유효하지 않거나 축 방향이 잘못된 경우, Invalid가 반환됩니다. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | 이 SRS의 차원 수를 반환합니다. 지리적 SRS의 경우 다음과 같습니다: 두 개 - 단일 지리적 SRS인 경우. 세 개 - 단일 2차원 지리적 SRS와 수직 SRS로 구성된 복합 SRS인 경우, 이때 세 번째 차원이 추가됩니다. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | 이 객체의 식별자가 EPSG 식별자인 경우 해당 코드를 반환합니다. 그렇지 않으면 -1을 반환합니다. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | 이 SRS의 지리적 기준점을 반환합니다. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | `true`를 반환합니다, 지리적 SRS는 항상 기본 자오선을 가지고 있기 때문입니다. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | `true`를 반환합니다, 지리적 SRS는 항상 기본 자오선을 가지고 있기 때문입니다. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | 이 식별 가능한 객체의 식별자. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | 이 SRS가 복합인지 여부를 반환합니다(두 개의 SRS가 결합된 경우). 복합 SRS에서 유효한 SRS 조합은 다음과 같습니다: Geographic SRS + Vertical SRS인 경우 복합 SRS의 유형은 Geographic이 됩니다. Projected SRS + Vertical SRS인 경우 복합 SRS의 유형은 Projected가 됩니다. 조합이 다르면 복합 SRS의 유형은 Unknown이 됩니다. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | 이 SRS가 단일인지 여부를 반환합니다(두 개의 SRS가 결합되지 않은 경우). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/)와 동일하지만 오류 메시지는 반환하지 않습니다. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | 이 객체의 이름. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | 이 SRS의 기준 자오선을 반환합니다. |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Geographic을 반환합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | 이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환을 생성합니다. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | 이 SRS를 WKT 문자열로 표현한 결과를 반환합니다. 결과 WKT 문자열은 OGC 01-009 사양과 일치하며 일반적으로 \"WKT1\"이라고 명명됩니다. |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | 차원을 설명하는 [`Axis`](../axis/)를 가져옵니다. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | 차원의 [`Unit`](../unit/)을 가져옵니다. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | 이 SRS가 다른 SRS와 동등한지 감지합니다. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | 이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환을 생성합니다. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | 이 SRS가 유효한지 확인합니다. |

### 또 보기

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


