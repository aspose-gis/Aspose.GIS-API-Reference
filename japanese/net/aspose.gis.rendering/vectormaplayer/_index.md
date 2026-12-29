---
title: "クラス VectorMapLayer。"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Rendering.VectorMapLayer クラス。マップ内のベクトルレイヤーデータを表すレイヤーです。"
type: docs
weight: 4450
url: /ja/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

[`Map`](../map/) 内のベクトルレイヤーデータを表すレイヤーです。

```csharp
public class VectorMapLayer : MapLayer
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | デフォルトのシンボライザで新しいインスタンスを作成します。 |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | デフォルトのシンボライザで新しいインスタンスを作成します。 |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | デフォルトのシンボライザで新しいインスタンスを作成します。 |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | 新しいインスタンスを作成します。 |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | デフォルトのシンボライザで新しいインスタンスを作成します。 |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | 新しいインスタンスを作成します。 |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | この `VectorMapLayer` が表すフィーチャーシーケンスです。 |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | マップレイヤーのワープオプションを指定します。 |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | レイヤーの不透明度です。 |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | レイヤーのフィーチャーをレンダリングするために使用するシンボライザです。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | リソースを解放します。 |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | 指定されたパスにある Styled Layer Descriptor ファイルからスタイルをインポートします。 |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | 指定されたパスにある Styled Layer Descriptor ファイルからスタイルをインポートします。 |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | 指定された Styled Layer Descriptor 文字列からスタイルをインポートします。 |

### 関連項目

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


