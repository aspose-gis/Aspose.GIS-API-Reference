---
title: "Dataset.CreateLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Dataset メソッド。 新しいベクターレイヤーを作成し、追加用に開きます。"
type: docs
weight: 70
url: /ja/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

新しいベクトルレイヤーを作成し、追記用に開きます。

```csharp
public virtual VectorLayer CreateLayer()
```

### 戻り値

書き込み用に開かれた [`VectorLayer`](../../vectorlayer/)。

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

新しいベクトルレイヤーを作成し、追記用に開きます。

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | 新しいレイヤーの空間参照系。 |

### 戻り値

書き込み用に開かれた [`VectorLayer`](../../vectorlayer/)。

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

新しいベクトルレイヤーを作成し、追記用に開きます。

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| オプション | DriverOptions | オープンオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 新しいレイヤーの空間参照系。 |

### 戻り値

書き込み用に開かれた [`VectorLayer`](../../vectorlayer/)。

### 例外

| 例外 | 条件 |
| --- | --- |
| NotSupportedException | このデータセットではレイヤーの作成はサポートされていません。 |
| IOException | I/O エラーが発生しました。 |
| [GisException](../../gisexception/) | レイヤー作成中にエラーが発生しました。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

指定された名前で新しいベクトルレイヤーを作成し、追記用に開きます。

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 名前 | String | レイヤーの名前。 |
| spatialReferenceSystem | SpatialReferenceSystem | 新しいレイヤーの空間参照系。 |

### 戻り値

書き込み用に開かれた [`VectorLayer`](../../vectorlayer/)。

### 例外

| 例外 | 条件 |
| --- | --- |
| NotSupportedException | このデータセットではレイヤーの作成はサポートされていません。 |
| IOException | I/O エラーが発生しました。 |
| [GisException](../../gisexception/) | レイヤー作成中にエラーが発生しました。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

指定された名前で新しいベクトルレイヤーを作成し、追記用に開きます。

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 名前 | String | レイヤーの名前。 |
| オプション | DriverOptions | オープンオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 新しいレイヤーの空間参照系。 |

### 戻り値

書き込み用に開かれた [`VectorLayer`](../../vectorlayer/)。

### 例外

| 例外 | 条件 |
| --- | --- |
| NotSupportedException | このデータセットではレイヤーの作成はサポートされていません。 |
| IOException | I/O エラーが発生しました。 |
| [GisException](../../gisexception/) | レイヤー作成中にエラーが発生しました。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


