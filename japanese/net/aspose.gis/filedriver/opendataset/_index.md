---
title: "FileDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileDriver メソッド。データセットを開きます"
type: docs
weight: 80
url: /ja/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

データセットを開きます。

```csharp
public Dataset OpenDataset(string path)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | データセットへのパスです。 |

### 戻り値

[`Dataset`](../../dataset/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |

### 関連項目

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

データセットを開きます。

```csharp
public Dataset OpenDataset(AbstractPath path)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | データセットへのパスです。 |

### 戻り値

[`Dataset`](../../dataset/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |

### 関連項目

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

データセットを開きます。

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | データセットへのパスです。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`Dataset`](../../dataset/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |

### 関連項目

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

データセットを開きます。

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | データセットへのパスです。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`Dataset`](../../dataset/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |

### 関連項目

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


