---
title: "クラス Extent"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Extent クラス。2 次元の空間バウンディングボックスです。"
type: docs
weight: 1610
url: /ja/net/aspose.gis/extent/
---
## Extent class

2 次元の空間バウンディングボックス。

```csharp
public class Extent : IEquatable<Extent>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Extent](extent/#constructor)() | 新しいインスタンスを作成します。 |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | 新しいインスタンスを作成します。 |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | エクステントの中心です。 |
| [Height](../../aspose.gis/extent/height/) { get; } | エクステントの高さです。 |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | この `Extent` が有効かどうかを判定します。 |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | `[`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)` がこのエクステントに関連付けられています。[`SpatialReferenceSystem`](./spatialreferencesystem/) が不明な場合は `null` になることがあります。異なる空間参照系間でエクステントを変換するには、[`GetTransformed`](./gettransformed/) を使用してください。 |
| [Width](../../aspose.gis/extent/width/) { get; } | 範囲の幅。 |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | X座標の最大値。 |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | X座標の最小値。 |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Y座標の最大値。 |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Y座標の最小値。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | このインスタンスをクローンします。 |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | この範囲が引数を含むかどうかを判断します。 |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | この範囲が引数を含むかどうかを判断します。 |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | この範囲が引数で定義された座標を含むかどうかを判断します。 |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | 現在のオブジェクトが同じ型の別のオブジェクトと等しいかどうかを示します。 |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | 指定されたオブジェクトが現在のオブジェクトと等しいかどうかを判定します。 |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | デフォルトのハッシュ関数として機能します。 |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | この範囲を含む、指定された[`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)の新しい範囲を返します。 |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | この範囲を拡張し、引数を含むようにします。 |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | この範囲を拡張し、指定された点を含むようにします。 |
| [GrowX](../../aspose.gis/extent/growx/)(double) | この範囲をX軸方向に拡張し、指定された値を含むようにします。 |
| [GrowY](../../aspose.gis/extent/growy/)(double) | この範囲をY軸方向に拡張し、指定された値を含むようにします。 |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | この範囲が引数と交差するかどうかを判断します。 |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | この範囲が引数と交差するかどうかを判断します。 |
| [Normalize](../../aspose.gis/extent/normalize/)() | [`XMin`](./xmin/) と [`XMax`](./xmax/) を、[`Width`](./width/) が負の場合に入れ替え、[`YMin`](./ymin/) と [`YMax`](./ymax/) を、[`Height`](./height/) が負の場合に入れ替えます。 |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | この範囲をそれを表す矩形ポリゴンに変換します。 |
| override [ToString](../../aspose.gis/extent/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |
| [operator ==](../../aspose.gis/extent/op_equality/) | '==' 演算子を実装します。 |
| [operator !=](../../aspose.gis/extent/op_inequality/) | '!=' 演算子を実装します。 |

### 関連項目

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


