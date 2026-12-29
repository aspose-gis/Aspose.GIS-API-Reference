---
title: "VectorLayer.UseAttributesIndex"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer メソッド。属性値でフィルタリング（WhereGreater など）を高速化するために属性インデックスをロードします。インデックスが存在しない場合は最初に作成します。forceRebuild を使用してインデックスの再作成を強制します。"
type: docs
weight: 200
url: /ja/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

属性インデックスをロードして、[`WhereGreater`](../../featuressequence/wheregreater/) のようなフィルタメソッドで属性値のフィルタリングを高速化します。インデックスが存在しない場合は最初に作成します。インデックスの再作成を強制するには *forceRebuild* を使用します。

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| indexPath | String | インデックスファイルへのパス。 |
| attributeName | String | インデックスを作成する属性の名前。 |
| forceRebuild | ブール | インデックスが既に存在していても再作成するかどうか。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | その名前の属性はレイヤーに存在しません。 |
| IOException | I/O エラーが発生しました。 |
| InvalidOperationException | 指定された属性のインデックスはすでにこのレイヤーにロードされています。 |
| [GisException](../../gisexception/) | ファイルは存在しますが、Aspose.GIS によって作成された属性インデックスファイルではありません。 |

### 関連項目

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

属性インデックスをロードして、[`WhereGreater`](../../featuressequence/wheregreater/) のようなフィルタメソッドで属性値のフィルタリングを高速化します。インデックスが存在しない場合は最初に作成します。インデックスの再作成を強制するには *forceRebuild* を使用します。

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| indexPath | AbstractPath | インデックスファイルへのパス。 |
| attributeName | String | インデックスを作成する属性の名前。 |
| forceRebuild | ブール | インデックスが既に存在していても再作成するかどうか。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | その名前の属性はレイヤーに存在しません。 |
| IOException | I/O エラーが発生しました。 |
| InvalidOperationException | 指定された属性のインデックスはすでにこのレイヤーにロードされています。 |
| [GisException](../../gisexception/) | ファイルは存在しますが、Aspose.GIS によって作成された属性インデックスファイルではありません。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


