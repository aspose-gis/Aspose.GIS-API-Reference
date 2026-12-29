---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IDatabaseDataSource メソッド。ジオスペーシャル データを読み取るメソッド"
type: docs
weight: 10
url: /ja/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

地理空間データを読み取るメソッド。

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 接続 | DbConnection | 接続オブジェクト。 |
| sqlParametrs | IDictionary`2 | SQL パラメータのセット |

### 戻り値

ReadVectorWrapper でラップされた InMemoryLayer の単一インスタンスを返し、要求に応じて追加のジオメトリ変換を実行します。

## 備考

接続は構成され、オープン状態である必要があります。

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

トランザクション内で地理空間データを読み取るメソッド。

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 接続 | DbConnection | 接続オブジェクト。 |
| トランザクション | DbTransaction | 現在のトランザクション。 |
| sqlParametrs | IDictionary`2 | SQL パラメータのセット |

### 戻り値

ReadVectorWrapper でラップされた InMemoryLayer の単一インスタンスを返し、要求に応じて追加のジオメトリ変換を実行します。

## 備考

接続は構成され、オープン状態である必要があります。

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


