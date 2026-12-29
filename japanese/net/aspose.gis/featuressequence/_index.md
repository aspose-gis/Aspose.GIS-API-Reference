---
title: "クラス FeaturesSequence"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.FeaturesSequence クラス。FeaturesSequence はベクトルフィーチャの集合を表します。"
type: docs
weight: 1660
url: /ja/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` はベクトルフィーチャの集合を表します。

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | この [`VectorLayer`](../vectorlayer/) のフィーチャのカスタム属性コレクションを取得します。 |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | このフィーチャシーケンスの空間参照系を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | コレクションを反復処理する列挙子を返します。 |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | このレイヤーの空間範囲を取得します。 |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | フィーチャシーケンスをレイヤーに保存します。 |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | フィーチャシーケンスをレイヤーに保存します。 |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | フィーチャシーケンスをレイヤーに保存します。 |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | フィーチャシーケンスをレイヤーに保存します。 |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | ジオメトリタイプでフィーチャを分割します。 |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | 属性値が提供された値と等しいフィーチャを選択します。 |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | 属性値が提供された値より大きいフィーチャを選択します。 |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | 属性値が提供された値以上のフィーチャを選択します。 |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | 範囲に基づいてフィーチャをフィルタリングします。 |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | 他のフィーチャシーケンス内のすべてのジオメトリの合成に基づいてフィーチャをフィルタリングします。 |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | 提供されたジオメトリに基づいてフィーチャをフィルタリングします。 |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | linq を使用して選択基準を単一のクエリに結合します。 |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | 属性値が提供された値と等しくないフィーチャを選択します。 |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | 属性が null でないフィーチャを選択します。 |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | 属性が null のフィーチャを選択します。 |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | 属性が設定されているフィーチャを選択します。 |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | 属性値が提供された値より小さいフィーチャを選択します。 |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | 属性値が提供された値以下のフィーチャを選択します。 |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | 指定された属性が設定されていないフィーチャを選択します。 |

### 関連項目

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


