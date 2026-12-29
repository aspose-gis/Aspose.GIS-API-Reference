---
title: "クラス Dataset"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Dataset クラス。データセットは VectorLayer インスタンスのコレクションです。"
type: docs
weight: 1430
url: /ja/net/aspose.gis/dataset/
---
## Dataset class

データセットは[`VectorLayer`](../vectorlayer/)インスタンスのコレクションです。

```csharp
public abstract class Dataset : IDisposable
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | このデータセットがベクトルレイヤーを作成できるかどうかを示す値を取得します。 |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | このデータセットがベクトルレイヤーを削除できるかどうかを示す値を取得します。 |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | このデータセットをインスタンス化した[`Driver`](./driver/)を取得します。 |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | このデータセット内のレイヤー数を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | データセットを作成します。 |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | データセットを作成します。 |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | データセットを作成します。 |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | データセットを作成します。 |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | データセットを開きます。 |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | データセットを開きます。 |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | データセットを開きます。 |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | データセットを開きます。 |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | データセットを開きます。 |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | 新しいベクトルレイヤーを作成し、追記用に開きます。 |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | 新しいベクトルレイヤーを作成し、追記用に開きます。 |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | 新しいベクトルレイヤーを作成し、追記用に開きます。 |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | 指定された名前で新しいベクトルレイヤーを作成し、追記用に開きます。 |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | 指定された名前で新しいベクトルレイヤーを作成し、追記用に開きます。 |
| [Dispose](../../aspose.gis/dataset/dispose/)() | `Dataset` が使用しているリソースを解放します。 |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | 指定された名前のレイヤーを編集用に開きます。 |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | 指定された名前のレイヤーを編集用に開きます。 |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | 指定されたインデックスのレイヤーの名前を取得します。 |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | 現在のデータセットに特定の名前のレイヤーがあるか確認します。 |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | 指定された名前のレイヤーを読み取り用に開きます。 |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | 指定されたインデックスのレイヤーを読み取り用に開きます。 |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | 指定された名前のベクトルレイヤーを削除します。 |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | 指定されたインデックスのベクトルレイヤーを削除します。 |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | データセット内のレイヤーの名前を変更します |

### 関連項目

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


