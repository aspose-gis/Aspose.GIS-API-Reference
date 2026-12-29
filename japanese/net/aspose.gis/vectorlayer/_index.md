---
title: "クラス VectorLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.VectorLayer クラス。ベクターレイヤーを表します。ベクターレイヤーは、ファイルに保存された地理的フィーチャのコレクションです。"
type: docs
weight: 5050
url: /ja/net/aspose.gis/vectorlayer/
---
## VectorLayer class

ベクトルレイヤーを表します。ベクトルレイヤーは、ファイルに保存された地理的フィーチャのコレクションです。

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | `VectorLayer` のフィーチャのカスタム属性コレクションを取得します。 |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | このレイヤーのフィーチャ数を取得します。 |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | このレイヤーをインスタンス化した [`Driver`](./driver/) を取得します。 |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | レイヤーのジオメトリのタイプを取得します。 |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | 指定されたインデックスの [`Feature`](../feature/) を取得します。 |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | このフィーチャシーケンスの空間参照系を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | レイヤーを作成し、新しいフィーチャを追加できるように開きます。 |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | レイヤーを作成し、新しいフィーチャを追加できるように開きます。 |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | レイヤーを作成し、新しいフィーチャを追加できるように開きます。 |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | レイヤーを作成し、追加書き込み用に開きます。 |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | レイヤーを作成し、新しいフィーチャを追加できるように開きます。 |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | レイヤーを作成し、追加書き込み用に開きます。 |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | レイヤーを作成し、追加書き込み用に開きます。 |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | レイヤーを作成し、追加書き込み用に開きます。 |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | レイヤーを読み取り用に開きます。 |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | レイヤーを読み取り用に開きます。 |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | レイヤーを読み取り用に開きます。 |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | レイヤーを読み取り用に開きます。 |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | `VectorLayer` の [`Driver`](./driver/) がサポートしている場合、レイヤーに新しいフィーチャを追加します。 |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | `VectorLayer` の [`Driver`](./driver/) がサポートしている場合、指定されたスタイルでレイヤーに新しいフィーチャを追加します。 |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | InMemory フォーマットとしてレイヤーのクローンを作成します。 |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | このレイヤーの属性コレクションに一致する属性を持つ新しいフィーチャを作成します（ただしレイヤーには追加しません）。フィーチャのデータ設定が完了したら、[`Add`](./add/) を使用してフィーチャをレイヤーに追加します。 |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | 他の `VectorLayer` の属性をこのレイヤーにコピーします。 |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | 他の `VectorLayer` の属性をこのレイヤーにコピーします。 |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | `VectorLayer` が使用しているリソースを解放します。 |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | 指定されたオブジェクトが現在のオブジェクトと等しいかどうかを判定します。 |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | 条件に従って [`Feature`](../feature/) のインデックスを検索します。 |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | コレクションを反復処理する列挙子を返します。 |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | このレイヤーの空間範囲を取得します。 |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | レイヤーを現在のレイヤーに結合します。 |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | ジオメトリでレイヤーを現在のレイヤーに結合します。 |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | 提供された点に最も近いフィーチャを取得します。 |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | 提供された座標に最も近いフィーチャを取得します。 |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | 指定されたインデックスの[`Feature`](../feature/)を削除します。 |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | 指定されたインデックスの[`Feature`](../feature/)を置き換えます。 |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | フィーチャシーケンスをレイヤーに保存します。 |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | フィーチャシーケンスをレイヤーに保存します。 |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | フィーチャシーケンスをレイヤーに保存します。 |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | フィーチャシーケンスをレイヤーに保存します。 |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | ジオメトリタイプでフィーチャを分割します。 |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | 属性インデックスをロードして、[`WhereGreater`](../featuressequence/wheregreater/) のようなフィルタメソッドで属性値によるフィルタリングを高速化します。インデックスが存在しない場合は最初に作成します。*forceRebuild* を使用してインデックスの再作成を強制します。 |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | 属性インデックスをロードして、[`WhereGreater`](../featuressequence/wheregreater/) のようなフィルタメソッドで属性値によるフィルタリングを高速化します。インデックスが存在しない場合は最初に作成します。*forceRebuild* を使用してインデックスの再作成を強制します。 |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | 空間インデックスをロードして、[`WhereIntersects`](../featuressequence/whereintersects/) や [`NearestTo`](./nearestto/) のようなフィルタメソッドで属性値によるフィルタリングを高速化します。インデックスが存在しない場合は最初に作成します。*forceRebuild* を使用してインデックスの再作成を強制します。 |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | 空間インデックスをロードして、[`WhereIntersects`](../featuressequence/whereintersects/) や [`NearestTo`](./nearestto/) のようなフィルタメソッドで属性値によるフィルタリングを高速化します。インデックスが存在しない場合は最初に作成します。*forceRebuild* を使用してインデックスの再作成を強制します。 |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | 属性値が提供された値と等しいフィーチャを選択します。 |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | 属性値が提供された値より大きいフィーチャを選択します。 |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | 属性値が提供された値以上のフィーチャを選択します。 |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | 範囲に基づいてフィーチャをフィルタリングします。 |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | 他のフィーチャシーケンス内のすべてのジオメトリの合成に基づいてフィーチャをフィルタリングします。 |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | 提供されたジオメトリに基づいてフィーチャをフィルタリングします。 |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | linq を使用して選択基準を単一のクエリに結合します。 |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | 属性値が提供された値と等しくないフィーチャを選択します。 |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | 属性が null でないフィーチャを選択します。 |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | 属性が null のフィーチャを選択します。 |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | 属性が設定されているフィーチャを選択します。 |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | 属性値が提供された値より小さいフィーチャを選択します。 |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | 属性値が提供された値以下のフィーチャを選択します。 |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | 指定された属性が設定されていないフィーチャを選択します。 |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | レイヤーを別の形式に変換します。 |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | レイヤーを別の形式に変換します。 |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | レイヤーを別の形式に変換します。 |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | レイヤーを別の形式に変換します。 |

### 関連項目

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


