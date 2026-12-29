---
title: "MapInfoInterchangeDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "MapInfoInterchangeDriver メソッド。レイヤーを作成し、新しいフィーチャの追加のために開きます。"
type: docs
weight: 40
url: /ja/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangedriver/createlayer/
---
## CreateLayer(string, MapInfoInterchangeOptions) {#createlayer_7}

レイヤーを作成し、新しいフィーチャの追加用に開きます。

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | MapInfoInterchangeOptions | ドライバー固有のオプション。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーはすでに存在します。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

レイヤーを作成し、新しいフィーチャの追加用に開きます。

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

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, MapInfoInterchangeOptions, SpatialReferenceSystem) {#createlayer_8}

レイヤーを作成し、新しいフィーチャの追加用に開きます。

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | MapInfoInterchangeOptions | ドライバー固有のオプション。 |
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
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)


