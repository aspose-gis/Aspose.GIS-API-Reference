---
title: "FileDriver.CreateDataset"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileDriver メソッド。データセットを作成します。"
type: docs
weight: 50
url: /ja/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

データセットを作成します。

```csharp
public Dataset CreateDataset(string path)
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
| [GisException](../../gisexception/) | データセット作成時のエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |
| InvalidOperationException | データセットはすでに存在します。 |

### 関連項目

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

データセットを作成します。

```csharp
public Dataset CreateDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | データセット作成時のエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |
| InvalidOperationException | データセットはすでに存在します。 |

### 関連項目

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

データセットを作成します。

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | データセット作成時のエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |
| InvalidOperationException | データセットはすでに存在します。 |

### 関連項目

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

データセットを作成します。

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | データセット作成時のエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはデータセットを開くことができません（[`CanOpenDatasets`](../canopendatasets/) を参照）。 |
| InvalidOperationException | データセットはすでに存在します。 |

### 関連項目

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


