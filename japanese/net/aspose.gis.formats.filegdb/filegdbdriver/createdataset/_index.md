---
title: "FileGdbDriver.CreateDataset"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileGdbDriver メソッド。データセットを作成します"
type: docs
weight: 50
url: /ja/net/aspose.gis.formats.filegdb/filegdbdriver/createdataset/
---
## CreateDataset(string, FileGdbOptions) {#createdataset_5}

データセットを作成します。

```csharp
public Dataset CreateDataset(string path, FileGdbOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | データセットへのパスです。 |
| オプション | FileGdbOptions | ドライバー固有のオプション。 |

### 戻り値

[`Dataset`](../../../aspose.gis/dataset/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../../aspose.gis/gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/) を参照）。 |
| InvalidOperationException | データセットはすでに存在します。 |

### 関連項目

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

データセットを作成します。

```csharp
public override Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | データセットへのパスです。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`Dataset`](../../../aspose.gis/dataset/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../../aspose.gis/gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/) を参照）。 |
| InvalidOperationException | データセットはすでに存在します。 |

### 関連項目

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, FileGdbOptions) {#createdataset_2}

データセットを作成します。

```csharp
public Dataset CreateDataset(AbstractPath path, FileGdbOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | データセットへのパスです。 |
| オプション | FileGdbOptions | ドライバー固有のオプション。 |

### 戻り値

[`Dataset`](../../../aspose.gis/dataset/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../../aspose.gis/gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/) を参照）。 |
| InvalidOperationException | データセットはすでに存在します。 |

### 関連項目

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


