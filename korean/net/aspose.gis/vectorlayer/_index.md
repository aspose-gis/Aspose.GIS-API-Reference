---
title: "VectorLayer 클래스"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.VectorLayer 클래스. 벡터 레이어를 나타냅니다. 벡터 레이어는 파일에 저장된 지리적 피처들의 컬렉션입니다."
type: docs
weight: 5050
url: /ko/net/aspose.gis/vectorlayer/
---
## VectorLayer class

벡터 레이어를 나타냅니다. 벡터 레이어는 파일에 저장된 지리적 피처의 컬렉션입니다.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## 속성

| 이름 | 설명 |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | 이 `VectorLayer`의 피처에 대한 사용자 정의 속성 컬렉션을 가져옵니다. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | 이 레이어의 피처 수를 가져옵니다. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | 이 레이어를 인스턴스화한 [`Driver`](./driver/)를 가져옵니다. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | 레이어의 지오메트리 유형을 가져옵니다. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | 지정된 인덱스의 [`Feature`](../feature/)를 가져옵니다. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | 이 피처 시퀀스의 공간 참조 시스템을 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | 레이어를 생성하고 새 피처를 추가할 수 있도록 엽니다. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | 레이어를 생성하고 새 피처를 추가할 수 있도록 엽니다. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | 레이어를 생성하고 새 피처를 추가할 수 있도록 엽니다. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | 레이어를 생성하고 새 피처를 추가할 수 있도록 엽니다. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | 읽기를 위해 레이어를 엽니다. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | 읽기를 위해 레이어를 엽니다. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | 읽기를 위해 레이어를 엽니다. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | 읽기를 위해 레이어를 엽니다. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | `VectorLayer`의 [`Driver`](./driver/)가 지원하는 경우 레이어에 새 피처를 추가합니다. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | `VectorLayer`의 [`Driver`](./driver/)가 지원하는 경우 지정된 스타일로 레이어에 새 피처를 추가합니다. |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | InMemory 형식으로 레이어 복제본을 생성합니다. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | 이 레이어의 속성 컬렉션과 일치하는 속성을 가진 새 피처를 생성하지만 레이어에 추가하지는 않습니다. 피처에 대한 데이터 설정을 마친 후, [`Add`](./add/)를 사용하여 피처를 레이어에 추가합니다. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | 다른 `VectorLayer`의 속성을 이 레이어에 복사합니다. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | 다른 `VectorLayer`의 속성을 이 레이어에 복사합니다. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | `VectorLayer`가 사용한 리소스를 해제합니다. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | 지정된 객체가 현재 객체와 같은지 여부를 확인합니다. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | 조건에 따라 [`Feature`](../feature/) 인덱스를 검색합니다. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | 컬렉션을 순회하는 열거자를 반환합니다. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | 이 레이어의 공간 범위를 가져옵니다. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | 현재 레이어에 레이어를 조인합니다. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | 지오메트리를 기준으로 현재 레이어에 레이어를 조인합니다. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | 제공된 점에 가장 가까운 피처를 가져옵니다. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | 제공된 좌표에 가장 가까운 피처를 가져옵니다. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | 지정된 인덱스에 있는 [`Feature`](../feature/)을 제거합니다. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | 지정된 인덱스에 있는 [`Feature`](../feature/)을 교체합니다. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | 피처 시퀀스를 레이어에 저장합니다. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | 피처 시퀀스를 레이어에 저장합니다. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | 피처 시퀀스를 레이어에 저장합니다. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | 피처 시퀀스를 레이어에 저장합니다. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | 피처를 기하학 유형별로 분할합니다. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | `[`WhereGreater`](../featuressequence/wheregreater/)`와 같은 필터 메서드에서 속성 값으로 필터링을 빠르게 하기 위해 속성 인덱스를 로드합니다. 인덱스가 존재하지 않으면 먼저 생성합니다. 인덱스 재생성을 강제하려면 *forceRebuild*를 사용합니다. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | `[`WhereGreater`](../featuressequence/wheregreater/)`와 같은 필터 메서드에서 속성 값으로 필터링을 빠르게 하기 위해 속성 인덱스를 로드합니다. 인덱스가 존재하지 않으면 먼저 생성합니다. 인덱스 재생성을 강제하려면 *forceRebuild*를 사용합니다. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | `[`WhereIntersects`](../featuressequence/whereintersects/)`와 `[`NearestTo`](./nearestto/)`와 같은 필터 메서드에서 속성 값으로 필터링을 빠르게 하기 위해 공간 인덱스를 로드합니다. 인덱스가 존재하지 않으면 먼저 생성합니다. 인덱스 재생성을 강제하려면 *forceRebuild*를 사용합니다. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | `[`WhereIntersects`](../featuressequence/whereintersects/)`와 `[`NearestTo`](./nearestto/)`와 같은 필터 메서드에서 속성 값으로 필터링을 빠르게 하기 위해 공간 인덱스를 로드합니다. 인덱스가 존재하지 않으면 먼저 생성합니다. 인덱스 재생성을 강제하려면 *forceRebuild*를 사용합니다. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | 제공된 값과 같은 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | 제공된 값보다 큰 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | 제공된 값보다 크거나 같은 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | 범위에 따라 피처를 필터링합니다. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | 다른 피처 시퀀스의 모든 기하학의 합집합을 기준으로 피처를 필터링합니다. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | 제공된 기하학을 기준으로 피처를 필터링합니다. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | linq를 사용하여 선택 기준을 하나의 쿼리로 결합합니다. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | 제공된 값과 다른 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | null이 아닌 속성을 가진 피처를 선택합니다. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | null인 속성을 가진 피처를 선택합니다. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | 속성이 설정된 피처를 선택합니다. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | 제공된 값보다 작은 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | 제공된 값보다 작거나 같은 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | 지정된 속성이 설정되지 않은 피처를 선택합니다. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | 레이어를 다른 형식으로 변환합니다. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | 레이어를 다른 형식으로 변환합니다. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | 레이어를 다른 형식으로 변환합니다. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | 레이어를 다른 형식으로 변환합니다. |

### 또 보기

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


