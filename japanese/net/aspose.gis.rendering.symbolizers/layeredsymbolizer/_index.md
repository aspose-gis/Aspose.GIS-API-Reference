---
title: "クラス LayeredSymbolizer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer クラス。�数の他のシンボライザーをレンダリングするシンボライザーです。"
type: docs
weight: 4280
url: /ja/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

複数のシンボライザをレンダリングするシンボライザです。

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | 新しいインスタンスを作成します。 |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | シンボライザーの数を取得します。 |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | 指定されたインデックスのシンボライザーを取得します。 |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | レンダリング順序を決定します。ByFeatures - 各フィーチャのすべてのシンボライザーをレンダリングし、次のフィーチャへ進みます。ByLayers - シンボライザーで全フィーチャをレンダリングし、次のシンボライザーへ進みます。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | 指定されたシンボライザーを追加します。 |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | コレクションを反復処理する列挙子を返します。 |

### 関連項目

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


