---
title: "Dataset.EditLayerAt"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Dataset メソッド。 指定された名前のレイヤーを編集用に開きます"
type: docs
weight: 100
url: /ja/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

指定された名前のレイヤーを編集用に開きます。

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| インデックス | Int32 | 編集するレイヤーのインデックス。 |
| オプション | DriverOptions | オープンオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 新しいジオメトリの空間参照系。 |

### 戻り値

編集用に開かれたレイヤーです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | 指定された名前のレイヤーが存在しません； Options オブジェクトの型がこのデータセットに対して正しくありません。 |
| ArgumentException | Options オブジェクトの型がこのデータセットに対して正しくありません。 |
| ArgumentNullException | 名前は `null` です。 |
| [GisException](../../gisexception/) | レイヤーからフィーチャを読み取る際にエラーが発生しました。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


