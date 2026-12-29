---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IDatabaseEditableDataSource メソッド。データベースへの蓄積された変更を保存できます"
type: docs
weight: 10
url: /ja/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

蓄積された変更をデータベースに保存できるようにします。

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| レイヤー | VectorLayer | 変更を追跡する機能を持つレイヤーです。 |
| 接続 | DbConnection | データベースへのオープン接続です。 |
| トランザクション | DbTransaction | Transaction |

### 戻り値

Task

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException |  |

## 備考

レイヤーに変更を追跡する機能がない場合、InvalidOperationException がスローされます。接続がオープンされていない場合も、InvalidOperationException がスローされます。

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


