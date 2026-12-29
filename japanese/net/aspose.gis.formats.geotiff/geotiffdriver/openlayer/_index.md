---
title: "GeoTiffDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeoTiffDriver メソッド。 レイヤーを読み取り用に開きます"
type: docs
weight: 20
url: /ja/net/aspose.gis.formats.geotiff/geotiffdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

レイヤーを読み取り用に開きます。

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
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
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, GeoTiffOptions) {#openlayer_4}

レイヤーを読み取り用に開きます。

```csharp
public RasterLayer OpenLayer(string path, GeoTiffOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | GeoTiffOptions | ドライバー固有のオプション。 |

### 戻り値

[`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) のインスタンス。

### 関連項目

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, GeoTiffOptions) {#openlayer_1}

レイヤーを読み取り用に開きます。

```csharp
public RasterLayer OpenLayer(AbstractPath path, GeoTiffOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | GeoTiffOptions | ドライバー固有のオプション。 |

### 戻り値

[`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) のインスタンス。

### 関連項目

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)


