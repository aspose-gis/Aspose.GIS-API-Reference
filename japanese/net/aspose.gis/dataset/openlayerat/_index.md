---
title: "Dataset.OpenLayerAt"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Dataset メソッド。指定されたインデックスのレイヤーを読み取り用に開きます"
type: docs
weight: 140
url: /ja/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

指定されたインデックスのレイヤーを読み取り用に開きます。

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| インデックス | Int32 | 開くレイヤーのインデックス。 |
| オプション | DriverOptions | オープンオプション。 |

### 戻り値

読み取り用に開かれたレイヤー。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options オブジェクトの型がこのデータセットに対して正しくありません。 |
| ArgumentOutOfRangeException | インデックスが範囲外です |
| ArgumentException | Options オブジェクトの型がこのデータセットに対して正しくありません。 |
| [GisException](../../gisexception/) | レイヤーからフィーチャを読み取る際にエラーが発生しました。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


