---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "DatabaseQueryDataSourceBuilder メソッド。結果のレイヤーを変更追跡可能に構成し、行われた変更を同期するデータソースを作成します"
type: docs
weight: 20
url: /ja/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

結果として得られるレイヤーを設定して変更を追跡し、行われた変更を同期するデータ ソースを作成します。

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| tableName | String | 変更が行われるテーブルの名前。 |
| identityAttribute | String | フィーチャーを一意に識別する属性として扱われるフィーチャーの属性です。 |
| overwriteSameKey | ブール | このフラグが true に設定されている場合、レイヤーに既に存在する同じ一意識別子を持つ新しく追加されたフィーチャは現在のものが上書きされ、差異が見つかった場合はデータが更新されたものとして読み取られます。 |
| dbFunc | String | 現在のデータベースの地理データ表現にバイナリデータを変換するために SQL クエリで提供される関数。 |

### 戻り値

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### 関連項目

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


