---
title: "RasterDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "RasterDriver メソッド。レイヤーを読み取り用に開きます"
type: docs
weight: 20
url: /ja/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

レイヤーを読み取り用に開きます。

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | RasterDriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) のインスタンス。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはラスターレイヤーを開くことができません（[`CanOpenLayers`](../canopenlayers/) を参照）。 |

### 関連項目

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

レイヤーを読み取り用に開きます。

```csharp
public RasterLayer OpenLayer(string path)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |

### 戻り値

[`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) のインスタンス。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはラスターレイヤーを開くことができません（[`CanOpenLayers`](../canopenlayers/) を参照）。 |

### 関連項目

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

レイヤーを読み取り用に開きます。

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |

### 戻り値

[`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) のインスタンス。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはラスターレイヤーを開くことができません（[`CanOpenLayers`](../canopenlayers/) を参照）。 |

### 関連項目

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

レイヤーを読み取り用に開きます。

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | RasterDriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) のインスタンス。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはラスターレイヤーを開くことができません（[`CanOpenLayers`](../canopenlayers/) を参照）。 |

### 関連項目

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)


