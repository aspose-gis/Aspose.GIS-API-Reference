---
title: "PostGisDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "PostGisDriver メソッド。データセットを開きます"
type: docs
weight: 30
url: /ja/net/aspose.gis.formats.postgis/postgisdriver/opendataset/
---
## PostGisDriver.OpenDataset method

データセットを開きます。

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 接続 | IDbConnection | データベースへの接続が開かれました。 |

### 戻り値

[`Dataset`](../../../aspose.gis/dataset/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 接続は `null` です。 |
| [GisException](../../../aspose.gis/gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [Dataset](../../../aspose.gis/dataset/)
* class [PostGisDriver](../)
* namespace [Aspose.Gis.Formats.PostGis](../../postgisdriver/)
* assembly [Aspose.GIS](../../../)


