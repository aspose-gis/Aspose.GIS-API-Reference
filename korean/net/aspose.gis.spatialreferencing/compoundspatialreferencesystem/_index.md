---
title: "클래스 CompoundSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem 클래스. 복합 SRS는 두 개의 기본 SRS를 결합하며, 그 중 어느 것도 복합일 수 없습니다."
type: docs
weight: 4510
url: /ko/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

복합 SRS는 두 개의 기본 SRS를 결합하지만, 그 중 어느 것도 복합일 수 없습니다.

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## 속성

| 이름 | 설명 |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | 이 객체를 반환합니다. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | 이 SRS를 [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/)으로 변환하여 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | 이 SRS의 지리적 표현을 반환합니다. 이 복합 SRS가 실제로 지리적 SRS를 나타내는 경우, 결과는 3차원 지리적 SRS(경도, 위도, 높이 차원)를 반환합니다. 그렇지 않으면 예외가 발생합니다. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | 이 SRS를 [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/)으로 변환한 결과를 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | 이 SRS의 투영 표현을 반환합니다. 이 복합 SRS가 실제로 투영 SRS를 나타내는 경우, 결과는 3차원 투영 SRS(X, Y, 높이 차원)를 반환합니다. 그렇지 않으면 예외가 발생합니다. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | 이 SRS를 [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/)으로 변환한 결과를 반환합니다. 변환이 가능한지 확인하려면 [`Type`](../spatialreferencesystem/type/)을 사용하십시오. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | 차원 수입니다. 복합 SRS의 경우 이는 기본 SRS들의 차원 수 합계입니다. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | 이 객체의 식별자가 EPSG 식별자인 경우 해당 코드를 반환합니다. 그렇지 않으면 -1을 반환합니다. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | 이 SRS의 지리적 기준점을 반환합니다. [`Head`](./head/)와 [`Tail`](./tail/) 모두 지리적 기준점을 가지고 있으면, 헤드의 지리적 기준점을 반환합니다. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | 복합 SRS는 기본 SRS 중 하나라도 지리적 기준점을 가지고 있으면 지리적 기준점을 가집니다. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | 복합 SRS는 기본 SRS 중 하나라도 본초 자오선을 가지고 있으면 본초 자오선을 가집니다. |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | 첫 번째 기본 SRS. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | 이 식별 가능한 객체의 식별자. |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | `true`를 반환합니다. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | 이 SRS가 단일인지 여부를 반환합니다(두 개의 SRS가 결합되지 않은 경우). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/)와 동일하지만 오류 메시지는 반환하지 않습니다. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | 이 객체의 이름. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | 이 SRS의 본초 자오선을 반환합니다. [`Head`](./head/)와 [`Tail`](./tail/) 모두 본초 자오선을 가지고 있으면, 헤드의 본초 자오선을 반환합니다. |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | 두 번째 기본 SRS. |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | 이 복합 SRS의 유형입니다. 이 복합 SRS가 지리적 및 수직 SRS의 조합인 경우 Geographic이 될 수 있으며, 투영 및 수직 SRS의 조합인 경우 Projected가 될 수 있습니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | 이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환을 생성합니다. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | 이 SRS를 WKT 문자열로 표현한 결과를 반환합니다. 결과 WKT 문자열은 OGC 01-009 사양과 일치하며 일반적으로 \"WKT1\"이라고 명명됩니다. |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | 차원을 설명하는 [`Axis`](../axis/)를 가져옵니다. |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | 차원의 [`Unit`](../unit/)을 가져옵니다. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | 이 SRS가 다른 SRS와 동등한지 감지합니다. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | 이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환을 생성합니다. |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | 이 SRS가 유효한지 판단합니다. 유효성 설명은 [`Validate`](../spatialreferencesystem/validate/)를 참조하십시오. |

### 또 보기

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


