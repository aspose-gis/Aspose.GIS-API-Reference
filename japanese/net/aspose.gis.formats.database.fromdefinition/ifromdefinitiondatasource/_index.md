---
title: "インターフェイス IFromDefinitionDataSource"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource インターフェイス。LINQ を通じてデータベースから地理空間データを読み取り、更新する機能を提供します。"
type: docs
weight: 1770
url: /ja/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

LINQ を介してデータベースから地理空間データを読み取り、更新する機能を提供します。

```csharp
public interface IFromDefinitionDataSource
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | データベースに対して LINQ クエリを実行できる IQueryable を実装したオブジェクトを返すプロパティです。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | 空のレイヤーを作成できます。データベースに新しいレコードを追加するだけの場合に便利です。その後、レイヤーは新たに追加されたレコードの編集に使用できます。 |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | 最後に抽出されたレイヤーに蓄積された変更を保存できるようにします。 |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | 必須構成、現在の接続。 |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | 必須設定ではありませんが、トランザクション内で一連の操作を実行する必要がある場合に使用します。 |

### 関連項目

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


