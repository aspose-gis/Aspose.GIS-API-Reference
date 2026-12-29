---
title: "클래스 Map"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Rendering.Map 클래스. Map은 Renderer를 통해 서로 겹쳐서 렌더링할 수 있는 레이어 컬렉션입니다."
type: docs
weight: 4170
url: /ko/net/aspose.gis.rendering/map/
---
## Map class

Map은 [`Renderer`](../renderer/)를 통해 서로 겹쳐서 렌더링할 수 있는 레이어 컬렉션입니다.

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Map](map/#constructor)() | `Map` 클래스의 새 인스턴스를 생성합니다. |
| [Map](map/#constructor_1)(Measurement, Measurement) | `Map` 클래스의 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | 맵의 배경 색상. 기본값은 투명입니다. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | 맵에 있는 레이어 수를 가져옵니다. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | 렌더링할 맵의 경계를 지정합니다. `null`로 설정하면, 모든 레이어의 모든 기하학을 포함하도록 렌더링 중에 범위가 계산됩니다. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | 맵의 시각적 높이. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | 지정된 인덱스의 레이어를 가져옵니다. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | 범위에 추가할 패딩을 지정합니다. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | 이 맵을 렌더링하고 [`Measurement`](../measurement/) 간 변환에 사용할 해상도입니다. 기본값은 96입니다. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | `[SpatialReferenceSystem](./spatialreferencesystem/)` 지도의. |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | 지도의 시각적 너비. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | 지도에 [`VectorMapLayer`](../vectormaplayer/)을 생성하고 추가합니다. 레이어는 추가 순서대로 렌더링됩니다. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | 지도에 레이어를 추가합니다. 레이어는 추가 순서대로 렌더링됩니다. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | 지도에 [`VectorMapLayer`](../vectormaplayer/)을 생성하고 추가합니다. 레이어는 추가 순서대로 렌더링됩니다. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | 기본 심볼라이저를 사용하여 [`VectorMapLayer`](../vectormaplayer/)을 생성하고 지도에 추가합니다. 레이어는 추가 순서대로 렌더링됩니다. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | 지도에 [`VectorMapLayer`](../vectormaplayer/)을 생성하고 추가합니다. 레이어는 추가 순서대로 렌더링됩니다. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | 기본 컬러라이저를 사용하여 [`RasterMapLayer`](../rastermaplayer/)을 생성하고 지도에 추가합니다. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | 지도에 [`VectorMapLayer`](../vectormaplayer/)을 생성하고 추가합니다. 레이어는 추가 순서대로 렌더링됩니다. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | 지도에 [`VectorMapLayer`](../vectormaplayer/)을 생성하고 추가합니다. 레이어는 추가 순서대로 렌더링됩니다. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | 지도에 [`VectorMapLayer`](../vectormaplayer/)을 생성하고 추가합니다. 레이어는 추가 순서대로 렌더링됩니다. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | 리소스를 해제합니다. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | 지도에 있는 레이어를 순회하는 열거자를 반환합니다. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | 지도를 파일로 렌더링합니다. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | 지도를 파일로 렌더링합니다. |

### 또 보기

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


