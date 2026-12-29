---
title: "VectorLayer.UseSpatialIndex"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer メソッド。WhereIntersects や NearestTo のようなフィルタメソッドで属性値によるフィルタリングを高速化するために空間インデックスをロードします。インデックスが存在しない場合は最初に作成します。forceRebuild を使用してインデックスの再作成を強制します。"
type: docs
weight: 210
url: /ja/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

[`WhereIntersects`](../../featuressequence/whereintersects/) や [`NearestTo`](../nearestto/) のようなフィルタメソッドで属性値によるフィルタリングを高速化するために空間インデックスをロードします。インデックスが存在しない場合は最初に作成します。*forceRebuild* を使用してインデックスの再作成を強制します。

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| indexPath | String | インデックスファイルへのパス。 |
| forceRebuild | ブール | インデックスが既に存在していても再作成するかどうか。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| IOException | I/O エラーが発生しました。 |
| InvalidOperationException | このレイヤーには空間インデックスがすでにロードされています。 |
| [GisException](../../gisexception/) | ファイルは存在しますが、Aspose.GIS が作成した空間インデックスファイルではありません。 |

### 関連項目

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

[`WhereIntersects`](../../featuressequence/whereintersects/) や [`NearestTo`](../nearestto/) のようなフィルタメソッドで属性値によるフィルタリングを高速化するために空間インデックスをロードします。インデックスが存在しない場合は最初に作成します。*forceRebuild* を使用してインデックスの再作成を強制します。

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| indexPath | AbstractPath | インデックスファイルへのパス。 |
| forceRebuild | ブール | インデックスが既に存在していても再作成するかどうか。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| IOException | I/O エラーが発生しました。 |
| InvalidOperationException | このレイヤーには空間インデックスがすでにロードされています。 |
| [GisException](../../gisexception/) | ファイルは存在しますが、Aspose.GIS が作成した空間インデックスファイルではありません。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


