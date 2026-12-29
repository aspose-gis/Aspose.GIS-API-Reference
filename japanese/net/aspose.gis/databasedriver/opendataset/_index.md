---
title: "DatabaseDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "DatabaseDriver メソッド。データセットを開きます。"
type: docs
weight: 10
url: /ja/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

データセットを開きます。

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 接続 | IDbConnection | データベースへの接続が開かれました。 |

### 戻り値

[`Dataset`](../../dataset/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 接続は `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


