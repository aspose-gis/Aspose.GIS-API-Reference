---
title: "インターフェイス IDatabaseEditableDataSource"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource インターフェイス。このインターフェイスを実装するオブジェクトは、変更を追跡しデータベースに保存する機能を持つレイヤーを受け入れることができます。"
type: docs
weight: 1720
url: /ja/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

このインターフェイスを実装するオブジェクトは、レイヤーを受け入れ、変更を追跡してデータベースに保存する機能を持ちます。

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## メソッド

| 名前 | 説明 |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | 蓄積された変更をデータベースに保存できるようにします。 |

## 備考

トラッカブルなレイヤーを取得するには、データソースを構成する際に [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) を呼び出し、その後 [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/) でレイヤーを取得する必要があります。

### 関連項目

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


