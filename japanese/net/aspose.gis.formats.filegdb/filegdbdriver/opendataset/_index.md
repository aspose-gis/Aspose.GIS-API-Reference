---
title: "FileGdbDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileGdbDriver メソッド。データセットを開きます"
type: docs
weight: 80
url: /ja/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

データセットを開きます。

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | データセットからレイヤーを読み取る際にエラーが発生しました。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |

### 関連項目

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

データセットを開きます。

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | データセットからレイヤーを読み取る際にエラーが発生しました。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |

### 関連項目

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

データセットを開きます。

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | データセットからレイヤーを読み取る際にエラーが発生しました。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |

### 関連項目

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


