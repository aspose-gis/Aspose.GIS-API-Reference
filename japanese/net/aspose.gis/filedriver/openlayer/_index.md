---
title: "FileDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileDriver メソッド。レイヤーを読み取り用に開きます。"
type: docs
weight: 90
url: /ja/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

レイヤーを読み取り用に開きます。

```csharp
public VectorLayer OpenLayer(string path)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルからフィーチャを読み取る際のエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはベクターレイヤーを開くことができません（[`CanOpenLayers`](../canopenlayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

レイヤーを読み取り用に開きます。

```csharp
public VectorLayer OpenLayer(AbstractPath path)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルからフィーチャを読み取る際のエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはベクターレイヤーを開くことができません（[`CanOpenLayers`](../canopenlayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

レイヤーを読み取り用に開きます。

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルからフィーチャを読み取る際のエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはベクターレイヤーを開くことができません（[`CanOpenLayers`](../canopenlayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

レイヤーを読み取り用に開きます。

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルからフィーチャを読み取る際のエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはベクターレイヤーを開くことができません（[`CanOpenLayers`](../canopenlayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


