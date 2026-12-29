---
title: "クラス Map"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Rendering.Map クラス。Map は Renderer を介して互いに重ねて描画できるレイヤーのコレクションです。"
type: docs
weight: 4170
url: /ja/net/aspose.gis.rendering/map/
---
## Map class

Map は [`Renderer`](../renderer/) を介して互いに重ねて描画できるレイヤーのコレクションです。

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Map](map/#constructor)() | `Map` クラスの新しいインスタンスを作成します。 |
| [Map](map/#constructor_1)(Measurement, Measurement) | `Map` クラスの新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | マップの背景色です。デフォルトは Transparent（透明）です。 |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | マップ内のレイヤー数を取得します。 |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | 描画するマップの境界を指定します。`null` に設定した場合、レンダリング中に全レイヤーのすべてのジオメトリを含むように範囲が計算されます。 |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | マップの視覚的な高さです。 |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | 指定されたインデックスのレイヤーを取得します。 |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | 範囲に追加するパディングを指定します。 |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | このマップを描画し、[`Measurement`](../measurement/) 間の変換に使用する解像度です。デフォルトは 96 です。 |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](./spatialreferencesystem/) のマップ。 |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | マップの視覚的幅。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | マップに[`VectorMapLayer`](../vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | マップにレイヤーを追加します。レイヤーは追加順に描画されます。 |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | マップに[`VectorMapLayer`](../vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | デフォルトのシンボライザを使用して[`VectorMapLayer`](../vectormaplayer/) を作成し、マップに追加します。レイヤーは追加順に描画されます。 |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | マップに[`VectorMapLayer`](../vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | デフォルトのカラーライザを使用して[`RasterMapLayer`](../rastermaplayer/) を作成し、マップに追加します。 |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | マップに[`VectorMapLayer`](../vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | マップに[`VectorMapLayer`](../vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | マップに[`VectorMapLayer`](../vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | リソースを解放します。 |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | マップ内のレイヤーを反復処理する列挙子を返します。 |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | マップをファイルにレンダリングします。 |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | マップをファイルにレンダリングします。 |

### 関連項目

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


