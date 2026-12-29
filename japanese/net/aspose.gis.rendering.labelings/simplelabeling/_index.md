---
title: "クラス SimpleLabeling"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling クラス。シンプルなラベリングは各フィーチャにラベルを配置します。"
type: docs
weight: 4150
url: /ja/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

シンプルなラベリングは、すべてのフィーチャーにラベルを配置します。

```csharp
public class SimpleLabeling : Labeling
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | `SimpleLabeling` クラスの新しいインスタンスを初期化します。 |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | `SimpleLabeling` クラスの新しいインスタンスを初期化します。 |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | `SimpleLabeling` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | フィーチャを処理する前にこのラベリングを構成するために使用されるコールバックです。 |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | テキストの色を決定します。 |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | テキストを描画するために使用するフォントファミリ。デフォルトはシステム依存の値です。 |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | テキストのサイズ。 |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | テキストに適用するスタイル。 |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | ラベリング用に変更されたフィーチャジオメトリに置き換える方法を提供します。このコールバックは [`FeatureBasedConfiguration`](./featurebasedconfiguration/) の直後に最初に呼び出されます。デフォルトは `null`（フィーチャジオメトリをそのまま使用）。 |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | テキストの周囲のハロー（ストローク）の色。 |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | テキストの周囲のハロー（ストローク）のサイズ。 |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | ラベルのソースとして使用する属性名。[`LabelExpression`](./labelexpression/) が設定されている場合は無視されます。レンダリング前に [`LabelAttribute`](./labelattribute/) または [`LabelExpression`](./labelexpression/) のいずれかを設定する必要があり、設定されていない場合は InvalidOperationException がスローされます。 |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | ラベルテキストをカスタマイズおよびフォーマットする方法を提供します。設定すると [`LabelAttribute`](./labelattribute/) を上書きします。レンダリング前に [`LabelAttribute`](./labelattribute/) または [`LabelExpression`](./labelexpression/) のいずれかを設定する必要があり、設定されていない場合は InvalidOperationException がスローされます。 |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | マルチパートジオメトリのレンダリング動作を指定します。デフォルトは All です。 |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | ラベル配置は、ラベルがフィーチャのジオメトリに対してどのように配置されるかを指定します。 |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | このラベルが他のラベルと重なる場合の優先度を示します。優先度が低いラベルは描画されません。デフォルトは 1000 です。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | このインスタンスをクローンします。 |

### 関連項目

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


