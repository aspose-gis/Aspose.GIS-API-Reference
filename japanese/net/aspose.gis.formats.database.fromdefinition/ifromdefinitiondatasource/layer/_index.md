---
title: "IFromDefinitionDataSource.Layer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IFromDefinitionDataSource プロパティ。 データベースに対して LINQ クエリを実行できる IQueryable を実装したオブジェクトを返すプロパティです。"
type: docs
weight: 10
url: /ja/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

データベースに対して LINQ クエリを実行できる IQueryable を実装したオブジェクトを返すプロパティです。

```csharp
public IQueryable<Feature> Layer { get; }
```

### 戻り値

IQueryable

## 備考

さらに、クエリは標準的な方法である ToArray() または ToList() を同期的に実行するか、全レイヤーの抽出を伴う非同期方式として [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/) を使用できます。

### 関連項目

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


