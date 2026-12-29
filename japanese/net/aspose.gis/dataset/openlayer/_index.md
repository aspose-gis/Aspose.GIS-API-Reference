---
title: "Dataset.OpenLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Dataset メソッド。指定された名前のレイヤーを読み取り用に開きます"
type: docs
weight: 130
url: /ja/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

指定された名前のレイヤーを読み取り用に開きます。

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 名前 | String | 開くレイヤーの名前。 |
| オプション | DriverOptions | オープンオプション。 |

### 戻り値

読み取り用に開かれたレイヤー。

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
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


