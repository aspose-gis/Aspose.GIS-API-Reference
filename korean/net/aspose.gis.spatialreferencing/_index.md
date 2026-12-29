---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing 네임스페이스는 공간 참조 좌표 참조 시스템을 다루는 클래스를 제공합니다."
type: docs
weight: 750
url: /ko/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` 네임스페이스는 공간 참조(좌표 기준 시스템)를 작업하기 위한 클래스를 제공합니다.

## 클래스

| 클래스 | 설명 |
| --- | --- |
| [Axis](./axis/) | 축은 SRS의 한 차원을 설명합니다. |
| [BursaWolfParameters](./bursawolfparameters/) | 다른 기준으로 변환하기 위한 Bursa-Wolf 공식의 매개변수를 포함하는 클래스입니다. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | 복합 SRS는 두 개의 기본 SRS를 결합하지만, 그 중 어느 것도 복합일 수 없습니다. |
| [Ellipsoid](./ellipsoid/) | 타원체는 지구를 근사하는 타원체를 나타냅니다. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | 지구 중심 SRS는 원점이 지구 중심에 있는 3차원 직교 SRS입니다. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | 지구 중심 SRS를 생성하기 위한 매개변수입니다. 매개변수에는 합리적인 기본값이 있어 일부만 지정하면 됩니다. 매개변수에 `null`을 할당하면 기본값이 사용됩니다. |
| [GeographicDatum](./geographicdatum/) | 지리 기준은 경도와 위도를 지구상의 특정 위치와 연결합니다. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | 지리적 SRS는 경도와 위도를 기반으로 하는 SRS입니다. 지리적 SRS는 2차원 또는 3차일 수 있습니다. 지리적 SRS가 3차원인 경우, 실제로는 2차원 SRS와 수직 SRS로 구성된 복합 SRS입니다. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | 지리적 SRS를 생성하기 위한 매개변수입니다. 매개변수에는 합리적인 기본값이 있어 일부만 지정하면 됩니다. 매개변수에 `null`을 할당하면 기본값이 사용됩니다. |
| [IdentifiableObject](./identifiableobject/) | EPSG 코드와 이름을 가질 수 있는 객체를 나타냅니다. |
| [Identifier](./identifier/) | 식별자를 나타냅니다 - 객체의 외부 설명에 대한 참조입니다. WKT에서 SRS를 생성하면, [`Identifier`](../aspose.gis.spatialreferencing/identifier/)는 "AUTHORITY" 키워드에 해당합니다. |
| [LocalDatum](./localdatum/) | 지역 공간 참조 시스템에서 측정에 사용되는 방법을 나타냅니다. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | 지역 SRS는 지구가 아닌 특정 객체와 관련된 좌표를 사용합니다. |
| [PrimeMeridian](./primemeridian/) | 본초자오선은 경도가 0으로 정의되는 자오선을 나타냅니다. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | 투영된 SRS는 지리적 SRS에 투영을 적용한 결과입니다. 투영된 SRS는 2차원 또는 3차원일 수 있습니다. 투영된 SRS가 3차원인 경우, 실제로는 2차원 투영 SRS와 1차원 수직 SRS로 구성된 복합 SRS입니다. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | 투영된 SRS를 생성하기 위한 매개변수입니다. 일부 매개변수에는 기본값이 있습니다. 일부 매개변수는 합리적인 기본값을 가지고 있어 지정하지 않아도 됩니다. 해당 매개변수에 `null`을 할당하면 기본값이 사용됩니다. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) 및 [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/)에는 기본값이 없으므로, 이 속성들에 `null`이 아닌 값을 지정해야 합니다. |
| [Projection](./projection/) | 매개변수를 가진 투영 방법을 나타내며, (경도, 위도)를 (x, y)로 변환합니다. |
| [SpatialReferenceSystem](./spatialreferencesystem/) | 공간 참조 시스템은 좌표를 지구상의 위치에 매핑합니다. 다양한 유형의 SRS가 있으며, [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/)을 참조하십시오. 또한, SRS 유형이 Geographic 또는 Projected인 경우, SRS는 복합이거나 단일일 수 있으며, [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/)을 확인하십시오. |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | 공간 참조 시스템 변환은 소스 공간 참조 시스템에서 대상 공간 참조 시스템으로 기하학을 변환합니다. |
| [TransformationException](./transformationexception/) | 좌표 변환 중 또는 변환 생성 중 오류가 발생하면 변환 예외가 발생합니다. |
| [Unit](./unit/) | 측정 단위를 나타냅니다. |
| [VerticalDatum](./verticaldatum/) | 수직 측정에 사용되는 방법을 나타냅니다. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | 수직 SRS는 높이 좌표를 설명하는 1차원 SRS입니다. |
## 열거형

| 열거형 | 설명 |
| --- | --- |
| [AxisDirection](./axisdirection/) | 축 방향은 축이 가리키는 방향을 정의합니다. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | 지구 중심 SRS에서 축의 순서를 나타냅니다. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | 지리적 SRS에서 축의 순서를 나타냅니다. |
| [ParameterType](./parametertype/) | [`Projection`](../aspose.gis.spatialreferencing/projection/)에서 매개변수 유형을 결정합니다. |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | 지리적 SRS에서 축의 순서를 나타냅니다. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | 공간 참조 시스템 유형을 나타냅니다. |


