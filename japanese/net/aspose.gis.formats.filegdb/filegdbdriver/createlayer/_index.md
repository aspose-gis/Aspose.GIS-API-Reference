---
title: "FileGdbDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileGdbDriver メソッド。レイヤーを作成し、新しいフィーチャの追加のために開きます"
type: docs
weight: 60
url: /ja/net/aspose.gis.formats.filegdb/filegdbdriver/createlayer/
---
## CreateLayer(string, FileGdbOptions) {#createlayer_8}

レイヤーを作成し、新しいフィーチャの追加用に開きます。

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | FileGdbOptions | ドライバー固有のオプション。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーはすでに存在します。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, FileGdbOptions, SpatialReferenceSystem) {#createlayer_9}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | FileGdbOptions | ドライバー固有のオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーはすでに存在します。 |
| NotSupportedException | ドライバーは空間参照系をサポートしていません。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーはすでに存在します。 |
| NotSupportedException | ドライバーは空間参照系をサポートしていません。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, FileGdbOptions, SpatialReferenceSystem) {#createlayer_3}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public VectorLayer CreateLayer(AbstractPath path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | FileGdbOptions | ドライバー固有のオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーはすでに存在します。 |
| NotSupportedException | ドライバーは空間参照系をサポートしていません。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


